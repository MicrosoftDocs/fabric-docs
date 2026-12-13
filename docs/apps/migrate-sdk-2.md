---
title: Migrate from SDK 1.x to 2.x
description: Learn how to upgrade a Fabric Apps project from SDK 1.x to 2.x, configure authentication and services, and update data queries.
ms.reviewer: mksuni
ms.topic: how-to
ms.date: 11/14/2026
ai-usage: ai-generated
---

# Migrate from SDK 1.x to 2.x

SDK 2.x uses `RayfinClient.create()` to configure authentication and the services your app uses. This guide shows you how to upgrade packages, update client configuration, and handle changes to query and mutation results.

Upgrading the client doesn't require a database migration or change backend routes. You need to update existing 1.x projects manually.

## Prerequisites

- An existing Fabric Apps project with a working 1.x client.
- Access to the project's frontend, shared, and Functions workspace manifests and lockfile.
- The generated data, connector, function, and storage schema modules for the capabilities your app uses.
- A working sign-in flow and a development app for verification.

Commit or back up your project before upgrading. Complete the migration and tests before deploying.

## Upgrade the packages together

Check the installed versions and the registry tags before selecting a release:

```bash
npm ls @microsoft/rayfin-client @microsoft/rayfin-auth @microsoft/rayfin-data @microsoft/rayfin-core --all
npm view @microsoft/rayfin-client dist-tags --json
```

Select a compatible SDK 2.x release and use the same exact version for the coordinated packages. Replace `<sdk-version>` with that version. This approach keeps the migration targeted to SDK 2.x even if the `latest` tag moves to another major release. For a browser app with app-owned data, install the following packages in the workspace that contains the client:

```bash
npm install "@microsoft/rayfin-client@<sdk-version>" "@microsoft/rayfin-auth@<sdk-version>" "@microsoft/rayfin-data@<sdk-version>"
```

Update `@microsoft/rayfin-core` to a compatible 2.x version in the workspace that owns decorated models. Add or upgrade the following packages only for the capabilities your project uses:

| Capability | Packages to coordinate |
| --- | --- |
| Fabric sign-in | `@microsoft/rayfin-auth-provider-fabric` and, for an external parent host, `@microsoft/rayfin-embed-host`. |
| Functions | `@microsoft/rayfin-functions` in the client workspace, and `@microsoft/fabric-user-data-functions` in the Functions workspace. |
| Connectors | `@microsoft/rayfin-connectors` and each connector-specific schema or runtime package used by the app. |
| Storage | `@microsoft/rayfin-storage` and the compatible modeling dependencies used by your folder declarations. |

For an npm workspace app, run installations from the root with `--workspace <workspace-name>` to target the appropriate workspace. Keep the project's root lockfile and existing workspace layout.

If your app uses Functions, also upgrade `@microsoft/fabric-user-data-functions` and its client, data, and core SDK dependencies. Updating the frontend alone doesn't upgrade the Functions worker.

## Replace the client constructor

Use a named import and move schema arguments to the capability factories:

| Historical 1.x API | SDK 2.x replacement |
| --- | --- |
| Default `RayfinClient` import | Named `import { RayfinClient } from '@microsoft/rayfin-client'`. |
| `new RayfinClient<Data, Functions>(config)` | `RayfinClient.create()` with explicit auth and services. |
| `new ConnectorsRayfinClient<Data, Functions, Connectors>(config, runtime)` | `connectorsService<Connectors>({ configs, runtime })` in the service map. |
| `new RayfinServerClient(config)` | `RayfinClient.create()` with `suppliedToken()`. |
| `ExtendableRayfinClient`, `RayfinClientBase`, or protected-transport subclasses | Synchronous service factories that receive the shared transport. |
| Imports from `@microsoft/rayfin-client/experimental` | Main client entry point and adapters from their owning packages. |
| `useProxy: true` with an omitted backend URL | Remove `useProxy` and explicitly set `baseUrl: ''` for intentional same-origin routing. |

Register each service explicitly when you replace the constructor. SDK 2.x doesn't include the 1.x constructors.

For example, compose an authenticated data client:

```typescript
import { RayfinClient } from '@microsoft/rayfin-client';
import { browserSession } from '@microsoft/rayfin-auth';
import { dataService } from '@microsoft/rayfin-data';
import type { UniversalAppSchema } from '@rayfin-app/shared';

export function createClient(baseUrl: string, publishableKey: string) {
  return RayfinClient.create({
    baseUrl,
    publishableKey,
    auth: browserSession({ storage: true }),
    services: { data: dataService<UniversalAppSchema>() },
  });
}

export type AppClient = ReturnType<typeof createClient>;
```

`RayfinClient.create()` is synchronous. Use `ReturnType` to infer a client type that includes the services you register.

## Preserve runtime configuration and routing

Keep the project's runtime configuration resolver before client construction. Deployment settings take precedence over local build-time defaults, so replacing the resolver with `VITE_*` values can point a promoted app at the wrong backend.

In the Universal App, update `createClient` and continue to use `await getRayfinClient()` to share the configured client across components and services.

For a project that needs its own resolver:

```typescript
import { resolveRayfinConfig } from '@microsoft/rayfin-client';
import { createClient } from './client.js';

const resolved = await resolveRayfinConfig({
  apiUrl: import.meta.env.VITE_RAYFIN_API_URL,
  publishableKey: import.meta.env.VITE_RAYFIN_PUBLISHABLE_KEY,
});

if (
  typeof resolved.baseUrl !== 'string' ||
  typeof resolved.publishableKey !== 'string' ||
  !resolved.publishableKey.trim()
) {
  throw new Error('Configure the app backend URL and publishable key.');
}

const client = createClient(resolved.baseUrl, resolved.publishableKey);
```

If your factory uses deployment metadata, also pass `resolved.runtimeConfig` as `runtimeConfig` on `RayfinClient.create()`. Display configuration errors rather than falling back to a different deployment.

Both authentication modes require `baseUrl` and a nonblank publishable key. For same-origin routing, use `baseUrl: ''`; an omitted URL isn't valid.

Keep options such as headers, timeout, fetch, and `functionsBaseUrl` in the client configuration. `functionsBaseUrl` changes only Functions routing. Configure connector endpoints and credentials on the server, separately from the app backend URL.

## Choose an authentication adapter

Select one adapter per client. Register all services that need the same user session on that client.

### Retain a managed session

Use `browserSession()` from `@microsoft/rayfin-auth` when the SDK manages sign-in, session storage, and refresh. Move historical client options into the adapter:

| 1.x client option | `browserSession` option |
| --- | --- |
| `authStorage` | `storage` |
| `persistSession` | `persistSession` |
| `autoRefreshToken` | `autoRefreshToken` |
| `multiTabSync` | `multiTabSync` |

The existing `client.auth` session methods and subscriptions remain available. Fabric authentication helpers still come from `@microsoft/rayfin-auth-provider-fabric` and accept `client.auth`:

```typescript
import { ensureSignedInWithFabric } from '@microsoft/rayfin-auth-provider-fabric';

// Use your configured client and Fabric options in a sign-in button handler.
const session = await ensureSignedInWithFabric(client.auth, fabricOptions);
```

Preserve the authentication gate, allowed origins, and existing Fabric identity flow. Call popup sign-in from a user gesture. Await `initEmbeddedAuth()` before rendering protected content in an embedded app; a stored session can belong to a different parent user.

To exchange an existing delegated Entra token, continue using `signInWithEntraToken(client.auth, { entraToken })` and the required backend configuration. `browserSession` doesn't acquire that Entra token. For Node.js session exchange, create an isolated client per user with `browserSession({ storage: false, multiTabSync: false })`. See [Configure Fabric SSO authentication](fabric-authentication.md).

### Supply a Rayfin access token

Use `suppliedToken()` from `@microsoft/rayfin-client` when your application already owns token acquisition and refresh:

```typescript
import { RayfinClient, suppliedToken } from '@microsoft/rayfin-client';
import { dataService } from '@microsoft/rayfin-data';
import type { UniversalAppSchema } from '@rayfin-app/shared';

export function createTokenClient(
  baseUrl: string,
  publishableKey: string,
  getAccessToken: () => string | null | Promise<string | null>,
) {
  return RayfinClient.create({
    baseUrl,
    publishableKey,
    auth: suppliedToken({ accessToken: getAccessToken }),
    services: { data: dataService<UniversalAppSchema>() },
  });
}
```

The provider is read for each request and can return a token synchronously or asynchronously. Acquisition failures reject that request before sending it. A fixed token string is also supported.

This adapter doesn't expose `client.auth`, start a browser session, or perform Fabric sign-in. Supply a Rayfin access token for app API requests, not an unexchanged Entra token. `suppliedToken()` without a token sends only the publishable key; it doesn't bypass backend authorization or make protected operations anonymous.

### Replace custom refresh hooks

Remove the top-level `getAccessToken`, `onRefreshNeeded`, and `onAuthExhausted` options. Neither shipped adapter accepts the two custom hooks. Use `browserSession()` for managed refresh, or attach application-owned hooks in a synchronous auth factory:

```typescript
import { RayfinClient, type ClientAuthFactory } from '@microsoft/rayfin-client';

export function createExternalAuthClient(
  baseUrl: string,
  publishableKey: string,
  getAccessToken: () => string | null,
  refresh: () => Promise<void>,
  exhausted: () => void,
) {
  const auth: ClientAuthFactory<undefined> = (http) => {
    http.setAccessTokenCallback(getAccessToken);
    http.setRefreshCallback(refresh);
    http.setAuthExhaustedCallback(exhausted);
    return undefined;
  };
  return RayfinClient.create({ baseUrl, publishableKey, auth });
}
```

After an HTTP 401, the transport awaits the refresh hook and retries with the current token. Update the token returned by `getAccessToken` before `refresh` completes. A second unauthorized response calls the exhaustion hook and surfaces the failure. This factory doesn't create `client.auth`.

## Register each capability

Keep existing operation calls on `client.data`, `client.functions`, `client.connectors`, and `client.storage`. Register the corresponding factory:

| Service | Factory and import owner | Schema or capability type owner |
| --- | --- | --- |
| Data | `dataService` from `@microsoft/rayfin-data` | `EntitySchema`, `TypedDataClients`, and query and mutation types from `@microsoft/rayfin-data`. |
| Functions | `functionsService` from `@microsoft/rayfin-functions` | `FunctionsSchema` from `@microsoft/rayfin-functions`. |
| Connectors | `connectorsService` from `@microsoft/rayfin-connectors` | `ConnectorsSchema`, `ConnectorConfig`, and connector config types from `@microsoft/rayfin-connectors`; connector-specific markers from their connector package. |
| Storage | `storageService` from `@microsoft/rayfin-storage` | `StorageSchema` and `StorageClient` from `@microsoft/rayfin-storage`. |

Import application schemas from your generated modules or shared contracts. Import service types from the packages listed in the table.

For boolean model fields, use the `boolean` decorator (`@boolean()`), not `bool`.

Add registrations to your existing service map. For example, after importing `functionsService`, `storageService`, and your generated schema types:

```typescript
services: {
  data: dataService<UniversalAppSchema>(),
  functions: functionsService<AppFunctionsSchema>(),
  storage: storageService<AppStorageSchema>(),
},
```

Enable each service in your app configuration and grant the required permissions before using it. SDK registration alone doesn't enable a service.

### Move connector configuration into its service

Move the historical client-level `connectors` map to `configs` inside `connectorsService`. Move connector runtimes and the host environment into the same adapter:

```typescript
import { connectorsService } from '@microsoft/rayfin-connectors';
import { fabricSemanticModel } from '@microsoft/rayfin-connector-fabric-semanticmodel';
import {
  connectorConfig,
  type SalesModelSchema,
} from '../../rayfin/connectors/salesModel/schema.js';

type AppConnectorsSchema = { salesModel: SalesModelSchema };

const connectors = connectorsService<AppConnectorsSchema>({
  configs: { salesModel: connectorConfig },
  runtime: { salesModel: fabricSemanticModel() },
});
```

Register this factory as `services: { connectors }` alongside your other services. Supply a configuration for each connector in the schema, and register any required runtimes, middleware, and decoders.

Connector declarations remain in the top-level `connectors` section of `rayfin.yml`, not `services.connectors.enabled`. Client registration and service configuration are separate.

Unlike the 1.x connector client, `connectorsService` defaults to standalone execution in browsers and Node.js. For local Node scripts that use CLI middleware, pass `host: { type: 'cli' }`. Keep the standalone default for deployed Node.js apps. This setting doesn't change authentication or source permissions. See [Connect Fabric Apps to Fabric data](connectors.md).

### Coordinate Functions contracts

Build the upgraded Functions workspace with its worker and SDK dependencies. Annotate the context parameter with `RayfinContext<Schema, Audiences>` and access resource tokens through `ctx.Tokens.<Audience>`. Declaring audiences in the context enables type checking; use `[]` for the third `udf.func()` argument.

Use typed `ctx.Secrets.NAME` for declared secrets instead of deprecated `getSecret()` calls, and retain generated secret declarations in the Functions compilation. For complete function authoring guidance, see [Use Functions in Fabric Apps](functions.md) and [Connect Functions to external resources](functions-connect-external-resources.md).

## Preserve query and mutation result shapes

SDK 2.x types reflect the fields returned by data operations. Update your UI to use those fields rather than treating every result as a complete entity.

### Retain the selected builder

`select()` returns a new builder. Execute the returned builder, not the original:

```typescript
const query = client.data.Note.where({ isPinned: { eq: true } });
const selected = query.select(['id', 'title']).first(25);
const rows = await selected.execute();
```

Each row contains `id` and `title`. Default reads without explicit selections return primary-key fields only. Related entities are also projected: selecting `notebook.name` doesn't return a complete notebook.

Use inline literal selections or `as const` tuples to retain precise field types. A dynamically chosen field list can't guarantee that every possible field is present. GraphQL date and boolean fields can have response types `Date | string` and `boolean | 'true' | 'false'`; normalize values at the application boundary.

### Merge or reread after a mutation

Create and update results aren't full entities. They include the primary key and supported input fields. Relationship results contain related keys rather than full objects. Don't replace a cached row with a partial mutation result.

For scalar-only changes, merge the returned patch into an already loaded row when its other values remain valid. Reread when you need server-generated fields, current related data, or a consistent view:

```typescript
const id = '11111111-2222-3333-4444-555555555555';
await client.data.Note.update({ id }, { title: 'Updated title' });

const rows = await client.data.Note.select(['id', 'title', 'content'])
  .where({ id: { eq: id } })
  .first(1)
  .execute();
const refreshedNote = rows[0] ?? null;
```

Update and delete use unique keys, not arbitrary filters that match multiple rows. `upsert()` remains a read followed by a separate create or update, not an atomic transaction.

Use `first()` to limit result sets and `executePaginated()` for growing lists. `execute()` returns one page.

Keep aggregations separate from row selections. Apply `where()` before `aggregate()` or `groupBy()`. The five aggregation operations require numeric fields; a standalone `count()` isn't available. See [Read and write data with GraphQL](read-write-data-graphql.md) for paging, aggregation, and CRUD examples.

## Replace extensions and release resources

Replace protected-transport subclasses with ordinary synchronous service factories. Factories receive the shared authenticated transport and a lifecycle argument. Register resource cleanup immediately:

```typescript
import type { ClientServiceFactory } from '@microsoft/rayfin-lib';

const healthService: ClientServiceFactory<{ check(): Promise<unknown> }> = (
  http,
  lifecycle,
) => {
  const timer = setInterval(() => {}, 60_000);
  lifecycle.onDispose(() => clearInterval(timer));
  return { check: () => http.get('/health') };
};
```

Add the factory under a nonreserved name, such as `services: { health: healthService }`. Factories return a service object or function synchronously; service methods can perform asynchronous work. Don't use async factories, depend on sibling services during construction, or dynamically replace registrations. Names such as `auth`, `runtimeConfig`, `dispose`, and `then` are reserved.

Call `client.dispose()` when its owning scope ends. Disposal closes admission to new transport requests and runs synchronous cleanup in reverse order. It isn't sign-out: it doesn't revoke tokens or delete stored credentials. Call `client.auth.signOut()` first if you intend to end the session. Disposal doesn't wait for or cancel every in-flight operation.

Use named `SdkError`, `NetworkError`, and `AuthError` exports for error handling. Inspect configuration and composition errors instead of suppressing them. For example, missing URLs, keys, or auth adapters fail before services initialize; requests after disposal fail with `CLIENT_DISPOSED`.

## Verify the migration

Verify installed dependencies from each consuming workspace, not just the project root:

```bash
npm ls @microsoft/fabric-user-data-functions @microsoft/rayfin-client @microsoft/rayfin-data @microsoft/rayfin-core --all
npm explain @microsoft/rayfin-data
node --input-type=module -e "console.log(import.meta.resolve('@microsoft/rayfin-data'))"
```

Repeat the entry-point check for other consumed packages. In workspace projects, also run `npm ls` with `--workspace <workspace-name>` for the frontend, Functions, and shared consumers.

Check that the client and Functions worker resolve compatible SDK versions. If you see incompatible `GraphQLEntityClient` types or a missing `bindPublicOperations`, use the preceding commands to locate mixed versions and align their dependencies.

Run the app's existing checks:

1. Run the TypeScript type-check, including the Functions and shared workspaces.
1. Run existing tests and the production build.
1. Test sign-in, refresh, sign-out, and embedded host identity changes for the flows your app uses.
1. Verify bounded reads, create, reload, update, and delete against the development app.
1. Verify connector result decoding and source permissions with the intended users and runtime identity.
1. Verify file operations and scope cleanup for the capabilities your app uses.

After these checks pass, follow your app's usual deployment process. For more information, see [Deploy a Fabric app](deploy-app.md).

## Related content

- [Programming model overview](programming-model.md).
- [Read and write data with GraphQL](read-write-data-graphql.md).
- [Configure Fabric SSO authentication](fabric-authentication.md).
- [Connect Fabric Apps to Fabric data](connectors.md).
- [Use Functions in Fabric Apps](functions.md).
- [Store and manage files in Fabric Apps](storage.md).
