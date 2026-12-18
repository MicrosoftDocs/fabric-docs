---
title: Add dynamic claims to Fabric app authentication
description: Define a server-side claims provider, deny sign-in when access isn't allowed, and use user-specific claims in Fabric app data policies.
ms.reviewer: mksuni
ms.topic: how-to
ms.date: 11/14/2026
ai-usage: ai-generated
---

# Add dynamic claims to Fabric app authentication

Dynamic claims attach user-specific application values to an access token when a user signs in or refreshes a session. Use them to look up an account membership or entitlement on the server, then enforce that value in your app's data policies.

Unlike [static custom claims](authentication.md#custom-claims), which you configure in `services.auth.customClaims`, dynamic claims come from a single server-side `udf.authClaims` provider. The provider can also refuse sign-in when the user isn't entitled to access the app.

## Prerequisites

- A Fabric app with [Fabric authentication](fabric-authentication.md) and [Functions](functions.md) configured.
- Compatible Rayfin CLI, SDK packages, and Functions worker extension with dynamic claims support.
- Dynamic claims enabled in the Fabric environment that hosts your app.
- A trusted, server-side source of entitlements keyed by the authenticated user's identifier.

> [!IMPORTANT]
> Dynamic claims are experimental and require service support in your Fabric environment. When the service isn't enabled, sign-in and refresh can issue tokens without invoking the provider. Data policies and functions must deny access when required claims are missing.

## Enable dynamic claims

Merge the following settings into `rayfin/rayfin.yml`. Preserve your existing authentication and Functions settings, including any configured Functions path.

```yaml
services:
  auth:
    dynamicClaims:
      enabled: true
  functions:
    enabled: true
```

Set `enabled: true` to invoke the provider when the service issues tokens. Use `enabled: false` to deploy the provider without invoking it. Users then receive no dynamic claims.

## Define the claims provider

Add exactly one inline `udf.authClaims` handler to your Functions entry point. Use the same `UserDataFunctions` instance as your other functions.

The following example uses a server-owned allow list. Replace `<verified-user-id>` with the identifier of a user you verified, and replace the example account value with that user's authorized account. Don't accept either value from browser input.

```typescript
import {
  UserDataFunctions,
  type AuthClaimsContext,
} from '@microsoft/fabric-user-data-functions';

const udf = new UserDataFunctions();

const memberships = new Map<
  string,
  { accountId: string; canApprove: boolean }
>([
  ['<verified-user-id>', { accountId: 'account-a', canApprove: false }],
]);

udf.authClaims(
  async (
    ctx: AuthClaimsContext,
  ): Promise<{ accountId: string; canApprove: boolean }> => {
    const membership = memberships.get(ctx.auth.userId);
    if (!membership) {
      ctx.denySignIn('You do not have access to this app.');
    }
    if (
      typeof membership.accountId !== 'string' ||
      !membership.accountId.trim() ||
      typeof membership.canApprove !== 'boolean'
    ) {
      throw new Error('The membership record is invalid.');
    }

    return {
      accountId: membership.accountId,
      canApprove: membership.canApprove,
    };
  },
);
```

For entitlements that change, replace the map with a trusted external lookup. Set a request timeout and validate the response. If the lookup fails, return an error rather than granting access with default claims.

Use `ctx.auth.userId` and `ctx.auth.email` to identify the user. The provider runs before the user receives a Rayfin access token, so it can't use a caller-authenticated data client or connection bindings. Clients can't invoke the provider directly.

### Claims contract and limits

Use an explicit, closed return type with required scalar properties:

- Return at most eight claims of type `string`, `number`, or `boolean`.
- Don't return optional properties, `null`, arrays, nested objects, mixed-type unions, or nonfinite numbers.
- Use claim names that start with an ASCII letter and contain only letters, digits, and underscores. Names must be at most 64 bytes.
- Don't reuse reserved token names, such as `sub`, `email`, `role`, `iss`, `aud`, or `exp`, or names beginning with `dc_`, `rfn_`, or `xms_`.
- Don't use names that collide case-insensitively with each other or with static custom claims.

Literal unions of one scalar type, such as `'basic' | 'premium'`, become that scalar type in the generated contract. They don't become a runtime allow list of literal values. Validate any business restrictions in the provider.

Run the Functions initializer or local apply command after adding or changing the provider:

```powershell
npx rayfin dev functions apply
```

The CLI generates `claims.generated.d.ts` and `claims.contract.json` in an `auth` folder next to the configured Functions folder. For example, `packages/functions` uses `packages/auth`, and `rayfin/functions` uses `rayfin/auth`. Include the declaration file in the TypeScript projects that use the claims to enable type checking.

The CLI bundles the claims contract with your functions for runtime validation. Keep the generated files with your deployment; you don't need to edit runtime metadata or add the contract to `rayfin.yml`.

### Look up entitlements in the app database

If your Fabric environment supports SQL access from claims providers, annotate the context with `AuthClaimsContext & WithSql` to use `ctx.sql`.

SQL access from claims providers supports only the `mssql` dialect.

Raw SQL runs as the app and bypasses entity policies. Use read-only, parameterized queries that filter by `ctx.auth.userId`. For the SQL API and its restrictions, see [Run SQL against the app database](functions.md#run-sql-against-the-app-database).

## Enforce claims in data policies

Use the generated claim names in a server-side `@role` policy. For example, restrict each signed-in user to documents in their authorized account:

```typescript
import { entity, role, text, uuid } from '@microsoft/rayfin-core';

@entity()
@role('authenticated', 'read', {
  policy: (claims, item) => claims.accountId.eq(item.accountId),
})
export class AccountDocument {
  @uuid() id!: string;
  @text({ max: 200 }) accountId!: string;
  @text({ max: 200 }) title!: string;
}
```

This policy grants only `read` access. Define write permissions separately. Use policy comparison expressions, such as `.eq()`, to compare claims with entity fields. For more information, see [Define data permissions](data-permissions.md).

## Read claims in the browser and in Functions

After authentication, `await client.auth.getClaims()` validates the current access token and returns its base claims plus app-defined claims, without exposing the token.

Browser custom claim values are strings even when the provider returns a number or boolean. For example, `canApprove: false` becomes `'false'`, not a JavaScript boolean. Compare with `claims.canApprove === 'true'`, not `Boolean(claims.canApprove)`. Use browser claims to adapt the UI, not as the authorization boundary.

In an ordinary function, `ctx.getClaims()` validates decoded claims against the bundled contract and returns the provider's declared scalar types. Use `ctx.user.id` for the authenticated caller's identifier; `ctx.auth.userId` belongs only to the claims provider.

For example, add this function to the same Functions entry point:

```typescript
import { RayfinContext } from '@microsoft/fabric-user-data-functions';

udf.func(
  'getMyAccount',
  async (
    ctx: RayfinContext,
  ): Promise<{ userId: string; accountId: string; canApprove: boolean }> => {
    const claims = ctx.getClaims();
    return {
      userId: ctx.user.id,
      accountId: claims.accountId,
      canApprove: claims.canApprove,
    };
  },
  [],
);
```

Missing, undeclared, or incorrectly typed dynamic claims cause `ctx.getClaims()` to throw. This error can happen when a token predates a contract change or dynamic claims are disabled. Don't replace that failure with an authorized default.

## Handle denial and provider failures

`ctx.denySignIn(reason)` intentionally refuses access. It returns `never`, so execution doesn't continue to return claims. Throwing the exported `SignInDeniedError` has the same effect.

The denial reason can be shown to the signing-in user. Don't include secrets, entitlement details, or another user's data. The service sanitizes the reason and limits it to 256 characters.

When the capability is enabled, provider exceptions, missing identity, missing output, and output that doesn't match the deployed contract fail token issuance rather than falling back to base claims.

Authentication operations reject with an `AuthError` from `@microsoft/rayfin-auth`:

| Error code | Meaning | App response |
| --- | --- | --- |
| `SIGN_IN_DENIED` | The provider refused access. A denied refresh also ends the session. | Show an access-denied message and stop authenticated work. |
| `AUTH_CLAIMS_UNAVAILABLE` | The provider timed out or couldn't be reached. | Offer a bounded retry rather than granting access. |
| `AUTH_CLAIMS_FAILED` | The provider failed, including when its function isn't deployed. | Correct the provider or deployment. |
| `AUTH_CLAIMS_INVALID_OUTPUT` | The provider's output doesn't match the deployed contract. | Align the provider and contract, then retry authentication. |

Handle these errors around sign-in and `client.auth.refreshSession()`. Display only a suitable user-facing message, and keep protected app content gated on authentication. Direct `signInWithEntraToken()` uses a fixed denial message instead of the provider's reason.

## Deploy and refresh claims

When you first enable dynamic claims, run a full deployment to apply the authentication settings and deploy the Functions service, provider, and generated contract together:

```powershell
npx rayfin up
```

For subsequent provider-only updates, deploy Functions:

```powershell
npx rayfin up functions deploy
```

The CLI updates the stored claims contract after the Functions deployment succeeds. A failed Functions deployment leaves the previous contract intact. A static-app-only deployment doesn't update the provider's contract.

Changes to the return shape can temporarily cause `AUTH_CLAIMS_INVALID_OUTPUT` between the code deployment and contract update. After a successful deployment, refresh existing sessions with `client.auth.refreshSession()` so their new tokens contain the current claims.

Entitlement changes take effect at the next successful token issuance, not by rewriting existing access tokens. Signing out clears the client's session; don't assume a browser UI change immediately revokes every previously issued token.

To stop invoking a failing provider, set `services.auth.dynamicClaims.enabled: false` and run `npx rayfin up` to apply the settings. This stops dynamic claim issuance, not all sign-in. Any policies and functions that require those claims must continue to deny access or fail when they're absent.

## Verify access

In the target Fabric environment, test the following scenarios:

1. Sign in as an allowed user, and verify the account claim in the browser and in a function.
1. Confirm that the data policy rejects reads from a different account.
1. Sign in as a user without membership, and confirm that authentication is denied.
1. Make the entitlement lookup fail, and confirm that no token is issued.
1. Change an entitlement, refresh the session, and verify the updated claim.
1. Remove access, refresh the session, and confirm that the session ends.

Complete these tests in the deployed app, including the denied sign-in and failed lookup scenarios.

## Related content

- [Authentication for Fabric Apps](authentication.md)
- [Define data permissions](data-permissions.md)
- [Use Functions in Fabric Apps](functions.md)
