---
title: Static content hosting for Fabric Apps
description: Learn how to configure, protect, and deploy static frontend applications alongside your Fabric Apps backend.
ms.reviewer: mksuni
ms.topic: how-to
ms.date: 11/14/2026
ai-usage: ai-generated
---

# Static content hosting for Fabric Apps

Fabric Apps includes a static content hosting service that builds, packages, and serves your frontend application alongside your backend APIs. When you enable static hosting, the CLI deploys your built assets to Fabric and provides a hosting URL. You can require users to sign in and have permission to view the Fabric app, or you can allow anonymous access to the hosted assets when tenant policy permits it.

## Prerequisites

- A Fabric Apps project with a frontend application (for example, React, Vue, or vanilla TypeScript).
- A build command that produces static output (for example, `npm run build`).
- Tenant settings that permit the app's intended access. Your Fabric administrator manages these settings.

## How static hosting works

When you deploy with static hosting enabled, the CLI performs these steps:

1. Runs your configured build command (for example, `npm run build`).
1. Validates that the output folder exists and contains files.
1. Packages all files into a compressed ZIP archive (maximum 100 MB).
1. Uploads the archive to the Fabric Apps host.
1. Applies the configured access setting and returns a hosting URL.

## Configure static hosting

Add a `staticHosting` section under `services` in your `rayfin/rayfin.yml` file:

```yaml
services:
  staticHosting:
    enabled: true
    folder: dist
    buildCommand: npm run build
    indexDocument: index.html
    assetAccess: protected
```

### Configuration options

| Option | Required | Default | Description |
| -------- | ---------- | --------- | ------------- |
| `enabled` | Yes | — | Set to `true` to enable static hosting. |
| `folder` | Yes | — | Output folder containing built static files, relative to `root`. |
| `root` | No | Project root | Root directory of the frontend project, relative to the project root. |
| `buildCommand` | No | — | Shell command to run before packaging (for example, `npm run build`). |
| `indexDocument` | No | — | Default document to serve for directory requests (for example, `index.html`). |
| `assetAccess` | No | `protected` for noninteractive deployments | Controls access to hosted assets. Use `protected` to require sign-in and permission to view the Fabric app, or use `public` to allow anonymous access when tenant policy permits it. Tenant controls can further restrict access. |

## Configure access to hosted assets

Set `assetAccess` to one of these values:

- **`protected`** - Requires users to sign in and have permission to view the Fabric app before they can retrieve hosted assets.
- **`public`** - Allows anyone with the hosting URL to retrieve hosted assets without signing in, subject to tenant controls.

Protected hosting controls access to the static files that Fabric Apps serves. It doesn't replace authentication and authorization in your application or APIs.

The first interactive `npx rayfin up` deployment prompts you to choose an access setting if `assetAccess` isn't configured. Noninteractive deployments use `protected` and save that setting to `rayfin.yml`.

To change the access setting after deployment, update `assetAccess`, and then run a full deployment:

```bash
npx rayfin up
```

The `npx rayfin up staticapp deploy` command updates content only. It doesn't apply a new `assetAccess` value.

### Tenant controls (preview)

Fabric administrators manage these controls in the [Fabric admin portal](https://app.fabric.microsoft.com/admin-portal), under **Tenant settings**. They aren't settings in `rayfin.yml`.

> [!IMPORTANT]
> These preview controls aren't available in every Fabric Apps environment. Check with your Fabric administrator before relying on a control to restrict access.

| Tenant setting | Default | Effect when enforced |
| --- | --- | --- |
| **Allow public-facing Fabric apps (preview)** | Enabled | Permits builders to configure anonymous access to static assets. Turning it off requires sign-in for affected apps, including apps already configured as `public`. It doesn't grant access to app data. |
| **Require authorized embedding for Fabric apps (preview)** | Disabled | Requires affected apps to run embedded in Fabric or in an authorized client that uses a Microsoft Entra app with delegated access to the Fabric app. Blocks standalone and public frontend access, regardless of the app's access setting. |
| **Enforce a strict content security policy for static-hosted Fabric Apps (preview)** | Disabled | Applies a non-customizable Content-Security-Policy (CSP) to public, protected, and embedded apps. Restricts browser requests to the app's own backend and supported service endpoints, and blocks scripts and other content from outside sources. |

Use **Apply to** to select the entire organization or specific security groups, with exclusions if needed.

When you publish, the access policy applies to both you and the app owner. When users open the app, the policy applies to the app owner. Both the publisher and owner must meet the policy requirements.

Tenant access controls only restrict the app's configured access. Allowing public-facing apps doesn't make a `protected` app public. Requiring authorized embedding takes precedence over allowing public-facing apps.

Where these controls are enforced, a deployment can fail if its access setting conflicts with tenant policy. Changes also affect existing apps without a redeployment. Allow up to one hour for tenant-setting changes to take effect.

For CSP compatibility checks and the admin configuration procedure, see [Content security policy for static-hosted Fabric apps](content-security-policy.md). Changing `assetAccess` doesn't bypass CSP.

### Example with a separate frontend directory

If your frontend code lives in a subdirectory:

```yaml
services:
  staticHosting:
    enabled: true
    root: frontend
    folder: dist
    buildCommand: npm run build
    indexDocument: index.html
    assetAccess: protected
```

This configuration resolves the output path to `<project-root>/frontend/dist`.

## Deploy static content

### Full deployment

When you run `npx rayfin up`, static content deploys automatically as part of the full stack deployment:

```bash
npx rayfin up
```

The CLI builds your frontend, packages the output, and uploads it alongside your backend configuration. After deployment, the CLI prints the hosting URL and writes it to your `.env.fabric-*` file as `VITE_RAYFIN_HOSTING_URL`.

### Standalone static deployment

Use the `staticapp deploy` subcommand to redeploy only your static content without rerunning the full deployment:

```bash
npx rayfin up staticapp deploy
```

This command is useful when you only changed the frontend code and want a faster iteration cycle.

#### Skip the build step

If you already built your frontend and want to deploy the existing output without rebuilding:

```bash
npx rayfin up staticapp deploy --skip-build
```

#### Enable verbose logging

Show detailed output during deployment:

```bash
npx rayfin up staticapp deploy --verbose
```

## Authentication callback configuration

When you enable static hosting, the Rayfin CLI automatically registers the hosting URL's bare origin in `allowedRedirectUris`. Fabric brokered authentication uses this origin for its browser handoff, even when you disable interactive authentication.

For example, if your hosting URL is `https://example.webapp.com`, the CLI adds this origin:

```yaml
services:
  auth:
    allowedRedirectUris:
      - http://localhost:5173
      - https://example.webapp.com
```

You don't need to register the hosting origin manually. The CLI updates the configuration and pushes it during deployment.

## Share a specific app view with deep links

When your app runs embedded in Fabric, use `@microsoft/rayfin-app-state-fabric` to preserve its selected view or filters in the Fabric URL. A recipient who opens the copied URL can return to the same view. The Fabric host owns the URL encoding and browser history; your app supplies a JSON-compatible state object.

Install the package in the frontend workspace. Replace `<sdk-version>` with the exact version used by your other SDK packages. For a Universal App:

```bash
npm install "@microsoft/rayfin-app-state-fabric@<sdk-version>" --workspace @rayfin-app/frontend
```

For a flat project, omit `--workspace`.

> [!NOTE]
> Deep-link support rolls out per tenant. Call `isSupported()` before exposing state-sharing features. It returns `undefined` for unsupported hosts, including standalone hosting. In that case, keep using your app's own routing instead of attempting to write state through the Fabric host.

### Restore and update view state

Create one app-state client for the lifetime of your frontend. Restore launch state before the first render, and subscribe to external navigation such as browser Back and Forward.

The following example restores a validated view name and returns a controller for user navigation. Pass your app's routing or component-state update function as `applyView`:

```typescript
import {
  createFabricAppStateClient,
  type FabricAppState,
} from '@microsoft/rayfin-app-state-fabric';

type View = 'overview' | 'details';

function readView(state: FabricAppState | undefined): View {
  return state?.view === 'details' ? 'details' : 'overview';
}

export async function initializeViewState(
  applyView: (view: View) => void,
) {
  const appState = createFabricAppStateClient();
  const capabilities = await appState.isSupported();
  if (capabilities) {
    const launchState = await appState.getLaunchState();
    applyView(readView(launchState));
  }
  const unsubscribe = capabilities
    ? appState.onStateChange((state) => {
        applyView(readView(state));
      })
    : undefined;

  return {
    canShareState: capabilities !== undefined,
    canUseHistory: capabilities?.canPush === true,
    async updateView(view: View): Promise<void> {
      applyView(view);
      if (capabilities) {
        await appState.setState({ view });
      }
    },
    dispose(): void {
      unsubscribe?.();
      appState.dispose();
    },
  };
}
```

Use `getLaunchStateSync()` when your first-render path can't await. If no state was seeded, use `getLaunchState()` for the asynchronous host fallback. On a supported host, an absent state restores your app's defaults. When support is unavailable, leave the app's current route unchanged, including any route restored after sign-in.

Use `setState()` for user navigation so Back can return to the previous view. Use `replaceState()` for app-initiated normalization or high-frequency changes, such as dragging a filter slider. Each write replaces the whole state object, so merge fields before writing if you need to preserve them.

The host's `canPush` capability indicates whether it can add history entries. A host can support shareable state without supporting Back and Forward. Don't expose history-dependent controls when `canPush` is `false`.

Leave `targetOrigin` unset; the embedding host's origin isn't necessarily the Fabric portal origin shown in the address bar. Handle rejected writes explicitly, and call `dispose()` when the app is torn down.

### Preserve the view through sign-in

A shared link doesn't grant access to the app or its data. Preserve the requested app route when your authentication guard redirects to sign-in, and restore it after authentication. Validate return routes as same-origin app paths, reject the sign-in route itself, and don't save the sign-in route as deep-link state.

Treat all launch and navigation state as untrusted input. Validate view names, record identifiers, and filters before they drive queries, and enforce authorization on the server. State is visible in URLs, copied links, browser history, screenshots, and logs. Never include secrets, tokens, or personal data.

Keep state small and JSON-compatible. Use an opaque identifier for larger or sensitive server-side state. The host reports its encoded-size and nesting-depth limits through `isSupported()`; writes that exceed those limits fail instead of silently truncating the state.

## Deployment size limits

- The compressed ZIP archive must not exceed **100 MB**.
- The CLI uses maximum compression to minimize upload size.
- If your build output exceeds the limit, optimize your assets by:
  - Excluding source maps from production builds.
  - Compressing or removing large images and videos.
  - Moving binary files to Fabric Apps storage instead of bundling them.

## Complete example

A full `rayfin.yml` configuration with static hosting, authentication, and data services enabled:

```yaml
id: my-app
name: my-app
version: 1.0.0
services:
  auth:
    enabled: true
    allowedRedirectUris:
      - http://localhost:5173
      - http://localhost:5173/auth/callback
    fabric:
      enabled: true
  data:
    enabled: true
    dialect: mssql
  staticHosting:
    enabled: true
    folder: dist
    buildCommand: npm run build
    indexDocument: index.html
    assetAccess: protected
```

## Test locally

Before deploying, verify your static build works locally:

1. Build your frontend:

   ```bash
   npm run build
   ```

1. Check that the output folder contains the expected files:

   ```bash
   ls dist
   ```

1. Serve the built files with a local static server:

   ```bash
   npx serve dist
   ```

1. Open the URL printed by the server and verify your application loads correctly.

## Troubleshoot deployment issues

### Tenant policy blocks deployment or access

If deployment reports a conflict with tenant policy, ask your Fabric administrator to check the applicable settings for both the publisher and the app owner. Configure an access setting permitted by those policies rather than retrying the same deployment.

If a public app starts requiring sign-in, check whether **Allow public-facing Fabric apps (preview)** was turned off. If standalone access is blocked, check **Require authorized embedding for Fabric apps (preview)** and open the app in Fabric or another authorized embedding client.

If browser requests or external assets stop loading, follow [Check apps after enabling the policy](content-security-policy.md#check-apps-after-enabling-the-policy).

### Static folder not found

If the CLI reports that the static folder doesn't exist:

- Verify the `folder` path in `rayfin.yml` is correct and relative to `root` (or the project root if `root` isn't set).
- Ensure your build command ran successfully and produced output in the expected directory.

### Empty static folder

An empty output folder usually means the build command failed or didn't produce output. Run the build command manually to check for errors:

```bash
npm run build
```

### Deployment exceeds size limit

If the ZIP exceeds 100 MB:

- Review your build output for unnecessary files (source maps, development assets).
- Configure your bundler to exclude source maps in production builds.
- Move large binary files to Fabric Apps storage.

### No remote endpoint is configured

The `npx rayfin up staticapp deploy` command requires an existing remote deployment. Run `npx rayfin up` first to configure the remote endpoint, then use `staticapp deploy` for subsequent updates.

## Related content

- [Content security policy for static-hosted Fabric apps](content-security-policy.md)
- [Deploy to Fabric](deploy-app.md)
- [Configure authentication](authentication.md)
- [Create your first project](create-app.md)
- [About tenant settings](../admin/about-tenant-settings.md)
