---
title: Manage function secrets
description: Learn how to store, list, and access function secrets securely during local development and in Microsoft Fabric.
ms.reviewer: mksuni
ms.topic: how-to
ms.date: 11/14/2026
ai-usage: ai-generated
---

# Manage function secrets

Use secrets to provide sensitive configuration, such as personal access tokens and API keys, to your functions. Never hard-code secret values in source code or expose them to the frontend. Read declared secrets through typed properties on `ctx.Secrets`.

## Prerequisites

- A Fabric app with functions initialized. For setup instructions, see [Use Functions in Fabric Apps](functions.md).
- The app deployed at least once with `npx rayfin up`. `rayfin secret set` and `rayfin secret list` target the active deployed item and fail when no remote endpoint exists.
- A secret value required by your function.

## Set a secret

From the app root, enable the functions feature and set the secret:

```powershell
npx rayfin secret set API_KEY
```

The command prompts for the value and masks your input. To update an existing secret, run the same command again. The new value replaces the existing value.

> [!IMPORTANT]
> Don't include a secret value in the command or commit it to source control.

## List secrets

List the configured secret names:

```powershell
npx rayfin secret list
```

The command displays secret names and timestamps, but never displays secret values.

## Access a secret from a function

Set a secret with the CLI before referencing it through `ctx.Secrets.NAME`. The CLI records its name in `rayfin.yml` and regenerates `src/secrets.generated.ts` in the Functions package selected by `services.functions.path`. Include that generated file in the Functions TypeScript compilation; don't edit it manually.

Declared secrets have type `string`. An undeclared name causes a compile error. If a declared secret has no value, reading it throws an error; configure the value before calling the function.

The following function accesses a GitHub repository with a personal access token (PAT). Declare its secret first:

```powershell
npx rayfin secret set GITHUB_PAT
```

Merge the following imports and function into the configured Functions entry point, reusing its existing `udf` instance. Grant the PAT only the necessary repository permissions, and authorize callers and requested repository paths before making requests. The PAT's permissions aren't the invoking user's permissions.

```typescript
import {
  UserDataFunctions,
  type RayfinContext,
} from '@microsoft/fabric-user-data-functions';

const udf = new UserDataFunctions();

udf.func(
  'getGitHubFile',
  async (
    owner: string,
    repo: string,
    path: string,
    ref: string,
    ctx: RayfinContext,
  ): Promise<string> => {
    const headers: Record<string, string> = {
      Accept: 'application/vnd.github.raw+json',
      'User-Agent': 'rayfin-app',
      Authorization: `Bearer ${ctx.Secrets.GITHUB_PAT}`,
    };

    const encodedPath = path
      .split('/')
      .map(encodeURIComponent)
      .join('/');
    const url =
      `https://api.github.com/repos/${encodeURIComponent(owner)}/` +
      `${encodeURIComponent(repo)}/contents/${encodedPath}` +
      `?ref=${encodeURIComponent(ref || 'main')}`;

    const response = await fetch(url, { headers });
    if (!response.ok) {
      throw new Error(`GitHub ${response.status}: ${await response.text()}`);
    }

    return response.text();
  },
  [],
);
```

The empty connections array indicates that the function doesn't declare an external resource audience. A PAT is a secret, not a platform-provided resource token.

## Configure secrets by environment

Provide secret values in the environment where the function runs:

- **Local development:** Add secret values to the `Values` section of `local.settings.json` in your configured Functions package, such as `packages/functions` in Universal App or `rayfin/functions` in a flat template. The local Functions host loads these values into the process environment.
- **Fabric:** Use `npx rayfin secret set <NAME>` for the active deployed item.

Use the same secret name in each environment. For example, configure `GITHUB_PAT` locally and in Fabric, then read `ctx.Secrets.GITHUB_PAT` in both environments. Functions use the configured secret value, or the environment variable during local development.

> [!IMPORTANT]
> Don't commit secret values in the Functions package's `local.settings.json` or any other file to source control. Store only nonsecret examples or placeholders in files that you commit.

## Related content

- [Use Functions in Fabric Apps](functions.md)
- [Programming model overview](programming-model.md)
- [Deploy a Fabric app to Fabric](deploy-app.md)
- [Migrate from SDK 1.x to 2.x](migrate-sdk-2.md)
