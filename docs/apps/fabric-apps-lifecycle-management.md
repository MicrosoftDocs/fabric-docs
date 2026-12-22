---
title: Fabric Apps lifecycle management guide
description: Learn about Git, CI/CD, and deployment approaches for building, releasing, and maintaining Fabric apps in production.
author: mehrsa
ms.author: mgolestaneh
ms.reviewer: mksuni
ms.topic: best-practice
ms.date: 12/02/2026
#customer intent: As a developer or platform engineer, I want to choose and set up a lifecycle management approach for my Fabric app so that I can release changes to production safely and repeatably.
---

# Fabric Apps lifecycle management guide

This article describes Git, CI/CD, and deployment approaches for building, releasing, and maintaining Fabric apps in production. It's intended for customer architects, developers, and platform teams.

> [!NOTE]
> Status: November 2026. Fabric Apps features evolve quickly; confirm against the linked Microsoft Learn articles before you standardize.

A Fabric app has two things to manage over its life: the source code your team writes (frontend, functions, data model, and Rayfin configuration) and the deployed Fabric app item that runs in a workspace. Every lifecycle approach in this guide is a different way of moving the first into the second, safely, across development, test, and production workspaces.

Microsoft supports four mechanisms today:

- **Rayfin CLI** (`rayfin up`), run by a developer.
- **A CI/CD pipeline**, such as Azure DevOps Pipelines or GitHub Actions, that runs the Rayfin CLI with a service principal.
- **Fabric Git integration.**
- **Fabric deployment pipelines.**

Fabric item definition APIs are also available for custom scripting.

> [!TIP]
> **Recommended default for production:**
>
> - Keep source code in Git.
> - Deploy with Azure DevOps Pipelines or GitHub Actions running the Rayfin CLI under a service principal.
> - Use one workspace per environment.
> - Promote the same tested commit from development to test to production behind an approval gate.
>
> The Fabric Apps product team recommends this code-first path for developer teams today because Fabric's native ALM doesn't build your app: it copies an already built definition between workspaces. Use Fabric Git integration and deployment pipelines alongside it, for example, to version the app next to other Fabric items or to give less technical teams a low-code release experience.

## What each deployment mechanism moves

Understanding what each mechanism moves helps you avoid most production surprises.

| Asset | Rayfin CLI | GitHub Actions | Azure DevOps Pipelines | Fabric Git integration | Fabric deployment pipelines |
|---|---|---|---|---|---|
| **Application source:** React frontend, functions, `rayfin.yml`, schema definitions | ✅ | ✅\* | ✅\* | ❌ | ❌ |
| **Built app definition:** frontend and function packages, configuration, storage rules, runtime `rayfin.yml` | ✅ | ✅\* | ✅\* | ✅ | ✅ |
| **Database schema** | ✅ | ✅\* | ✅\* | ✅ | ✅ |
| **Database rows and application data** | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Uploaded storage objects and files** | ❌ | ❌ | ❌ | ❌ | ❌ |
| **User accounts and runtime state** | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Secret names and definitions** | ✅ | ✅\* | ✅\* | ✅ | ✅ |
| **Secret values** | ❌ | ❌ | ❌ | ❌ | ❌ |

\* GitHub Actions and Azure DevOps don't independently understand Rayfin assets. They automate the Rayfin CLI, for example, by running `rayfin up`. Therefore, the CLI determines what they can deploy.

Two consequences follow. First, an app definition isn't a backup: database rows, uploaded files, user accounts, and secret values are never transferred. Second, the definition holds built packages, not loose source files, so you must keep the original application source under version control.

## Choose a deployment approach

Choose based on where you want to manage your source code, how much automation you need, and whether you want a code-first or Fabric-native deployment experience.

| Approach | Choose this when... | What gets deployed | Key benefit | Considerations |
|---|---|---|---|---|
| **Rayfin CLI** | You're developing or testing locally and want the fastest path from source code to a Fabric workspace. | Builds and deploys the app from your local source. | **Best for development.** Fast iteration and deployment directly from source. | A developer starts each deployment. It doesn't provide an approval or release workflow by itself. |
| **GitHub Actions or Azure DevOps Pipelines + Rayfin CLI** | You want automated CI/CD for production applications. | The pipeline runs the Rayfin CLI to build from source and deploy the app. | **Best for code-first CI/CD.** Repeatable deployments, reviews, approvals, audit history, and security scanning. | You own and configure the pipeline, the service principal credentials, and the required tenant settings. |
| **Fabric Git integration** | You want to version the deployed Fabric app alongside other Fabric items in Git. | Versions the Fabric app definition, including built packages, rather than the original application source. | **Best for Fabric workspace source control.** Git history and branching integrated with Fabric. | Not a replacement for source-code CI/CD. The application source isn't reconstructed from the Fabric Git representation. |
| **Fabric deployment pipelines** | You want a Fabric-native way to promote an existing app through development, test, and production. | Promotes the Fabric app definition between Fabric workspaces and stages. | **Best for Fabric-native promotion.** Built-in compare, deployment history, and release UI. | Doesn't build the application from source. Environment-specific settings and secret values might require configuration in the target stage. |
| **Fabric item definition APIs** | You're building custom platform automation or managing apps across many workspaces. | Creates or updates Fabric app items through APIs. | **Best for advanced automation.** Maximum programmatic control. | Lowest-level option. Your automation must handle deployment orchestration, permissions, errors, and long-running operations. |

These approaches combine. A common enterprise pattern uses a CI/CD pipeline for releases, Fabric Git integration to keep the development workspace's definition visible in Git next to other Fabric items, and the Rayfin CLI for each developer's inner loop. If you use Fabric Git integration, keep the app's source code in its own repository. To deploy one app to many customer or business-unit workspaces, use a CI/CD pipeline with a matrix of target workspaces, or the item definition APIs for custom orchestration.

These patterns also map onto Microsoft's general [Fabric CI/CD options](../cicd/manage-deployment.md): the CI/CD pipeline approach follows the "shared release commit" option (a release tag on main deploys the same commit to test, then to production after approval), deployment pipelines are the "deployment pipelines" option, and per-customer workspace fan-out follows the ISV option.

## Reference architecture

### Environments

Use a separate Fabric workspace for each stage, each holding its own independent Fabric app item. These are three deployments of the same Git-controlled app, not three codebases. Create workspaces in advance; the CLI and the GitHub Actions workflow don't create them.

| Stage | Workspace | Triggered by | Purpose and gate |
|---|---|---|---|
| Local | None (local dev server) | Developer | `npm run dev` against a dev workspace backend |
| Dev | `my-app-dev` | Merge to main (automatic) | Integration tests; fast feedback |
| Test / Staging | `my-app-test` | Promotion of the same commit or release tag | End-to-end, user acceptance, and security tests |
| Prod | `my-app-prod` | Manual approval | Schema-change review and dry-run validation, then deploy, then smoke tests |

### Branching and release flow

1. Developers work on short-lived feature branches and open pull requests into main.
1. The pull request gate builds the app, runs unit tests and security scans, and requires code-owner review.
1. Merging to main deploys automatically to the development workspace.
1. A release tag (for example, `v1.5.0`) deploys that exact commit to the test workspace.
1. After validation, a protected production environment requires approval. The pipeline runs dry-run validation, then deploys the same tag and commit SHA to production.
1. If test validation fails, fix in a branch, merge, tag a new version, and repeat. Never move an existing tag to a different commit.

The rule that holds this together: the Git commit is the release unit. Production always receives exactly the commit that passed testing, so you always know what's running.

### Data in non-production environments

Developers shouldn't need production data to build features. Back development and test workspaces with a semantic model or database that has the production schema but representative, non-sensitive data. All changes flow into Git through pull requests, reviewed at the level of rigor appropriate to the app. This rule matters more as AI coding agents join the team, because anything a developer can reach, an agent acting for them can also reach.

## Approaches in detail

### Rayfin CLI: the developer inner loop

The Rayfin CLI powers every code-first approach, so every developer should know these commands.

| Task | Command |
|---|---|
| Sign in (interactive) | `npx rayfin login` (add `--tenant <id>` to target a tenant; `npx rayfin login status` to check) |
| Scaffold a new app | `npm create @microsoft/rayfin@latest my-app --workspace my-app-dev` (or `npx rayfin init` in an existing project) |
| Deploy to a workspace | `npx rayfin up --workspace my-app-dev` |
| Validate inputs and resolve the workspace without deploying | `npx rayfin up --dry-run --verbose` |
| Apply schema-only changes | `npx rayfin up db apply` |
| List recorded deployments and switch the active one | `npx rayfin up list`, `npx rayfin up switch my-app-prod` |
| Check deployment health | `npx rayfin up status` |

The first deploy creates the Fabric app item, applies the database schema, and uploads static content when static hosting is enabled. The CLI records deployments in `rayfin/.deployments.json` and writes the active deployment's values to `rayfin/.env`. Keep both files out of source control; use per-environment pipeline settings rather than committing these local deployment records as shared configuration.

`rayfin up switch` only selects an existing deployment and rewrites `rayfin/.env`; it doesn't deploy any code. To promote manually, switch to the target deployment, and then run `rayfin up` to deploy your changes to it. Manual promotion works for small teams, but nothing enforces review, testing, or approval. Move to a CI/CD pipeline before an app becomes business critical.

For more information, see [Manage dev and prod environments with the Rayfin CLI](dev-prod-workflow.md).

### CI/CD with GitHub Actions or Azure DevOps and the Rayfin CLI (recommended)

Microsoft documents a [GitHub Actions workflow](deploy-github-actions.md) that signs in to Fabric with a service principal, installs the Rayfin CLI, and runs `rayfin up` to apply code, database schema, and static content to a target workspace. The same steps work in Azure DevOps Pipelines.

> [!IMPORTANT]
> This workflow depends on service principal sign-in (`rayfin login --service-principal`). Support for this option depends on your Rayfin CLI version, and the [CLI reference](cli-reference.md#rayfin-login) currently lists it as not supported. Before you adopt the workflow, run `npx rayfin login --help` with the CLI version you pin in your pipeline and confirm that service principal sign-in is available.

#### One-time setup

1. Register an app in Microsoft Entra ID and create a client secret. Record the client ID and tenant ID.
1. Ask your Fabric administrator to enable the tenant setting that allows service principals to use Fabric APIs.
1. Grant the service principal Contributor or higher on each target workspace, and only on those workspaces. For apps with functions, also verify that the deployment identity owns the User Data Functions item; workspace access alone doesn't grant permission to modify or publish its code. See [Functions limitations](functions.md#limitations).
1. In GitHub, store `CLIENT_ID`, `TENANT_ID`, `CLIENT_SECRET`, and `FABRIC_WORKSPACE_NAME` as secrets. For multiple stages, use GitHub Environments (`dev`, `test`, `prod`) with environment-scoped secrets and required reviewers on `prod`. In Azure DevOps, use variable groups or a service connection with equivalent stage-scoped secrets and approvals.

#### Core workflow

Adapted from the [Microsoft Learn sample](deploy-github-actions.md); save as `.github/workflows/deploy-to-fabric.yml`.

```yaml
name: Deploy to Fabric
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      force:
        description: 'Allow destructive schema changes that may result in data loss'
        type: boolean
        default: false
concurrency:
  # Single-target sample: share this group with workflows deploying to this workspace.
  group: fabric-app-deployment
  cancel-in-progress: false
permissions:
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      CLIENT_ID: ${{ secrets.CLIENT_ID }}
      TENANT_ID: ${{ secrets.TENANT_ID }}
      CLIENT_SECRET: ${{ secrets.CLIENT_SECRET }}
      FABRIC_WORKSPACE_NAME: ${{ secrets.FABRIC_WORKSPACE_NAME }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm install -g @microsoft/rayfin-cli
      - run: rayfin login --service-principal -t "$TENANT_ID" -u "$CLIENT_ID" -p "$CLIENT_SECRET"
      - run: |
          EXTRA_ARGS=""
          if [[ "${{ inputs.force }}" == "true" ]]; then EXTRA_ARGS="--force"; fi
          rayfin up --workspace "$FABRIC_WORKSPACE_NAME" --yes $EXTRA_ARGS
```

**What the workflow does.** A push to main deploys automatically. The manual **Run workflow** button exposes a `force` option for destructive schema changes, which stays off for normal deploys. `npm ci` installs the project's locked dependencies so that build steps run against the committed lockfile; install any service packages that sit outside the npm workspace root separately. Every run joins one shared concurrency group, so only one deployment to the workspace runs at a time, whichever branch triggered it. A newer run waits in the queue instead of canceling the active one, because canceling a run can interrupt schema application without rolling it back. Give every workflow that deploys to the same workspace the same group name, and use a different group for each target workspace. `--yes` accepts non-destructive prompts only. When the run finishes, the log prints the app URL and the deployment ID; keep these for support cases.

**Hardening it for production.** The sample is a starting point. For a multi-stage release, split it into dev, test, and prod jobs bound to GitHub Environments, trigger test and prod from a release tag, and add a `rayfin up --dry-run --verbose` validation step before the prod deploy. Pin the CLI version (`@microsoft/rayfin-cli@<version>`) instead of installing the latest, and never expose the `force` option on the production job.

### Fabric Git integration

Git integration versions the app definition, not the source project. A workspace admin sets it up for a whole workspace. It supports Azure DevOps and GitHub (cloud), and includes the Fabric app alongside other supported items such as lakehouses, warehouses, notebooks, semantic models, and User Data Functions.

**Setup.** Open **Workspace settings**, select **Git integration**, choose the provider, then the repository, branch, and folder, and select **Connect and sync**. If the folder is empty, the initial sync commits the workspace items. The workspace then shows a Git status column, and the app reads **Synced** when the workspace matches Git.

The following files land in the repository:

| Path | Contents | How to manage it |
|---|---|---|
| `rayfin.yml` | Runtime services, connector declarations, and secret names (no values) | Represents runtime configuration, not a copy of your local `rayfin/rayfin.yml` |
| `data/dab-config.json` | Data API configuration and database schema for your entities | Review schema changes before deploying; removing or changing fields can be destructive |
| `connectors/<name>/dab-config.json` | Data API configuration per connector | Review workspace and item IDs for each target environment |
| `frontend/static-app.zip` | Built frontend assets | Rebuild from source; not editable source |
| `functions/functions-app.zip` and `deploymetadata.json` | Function bundle and its generated manifest | Rebuild from source; always keep the two files together |
| `storage/storage-config.json` | Storage folders and access rules (not uploaded files) | Preserve generated rules |
| `.platform` | Item metadata and the logical ID | Never change the logical ID; Fabric uses it to link Git to the workspace item |
| `.fabric-app-metadata.json` | Package version information | Preserve when editing an exported definition |

Environment-specific files (`rayfin.config.json`, `config.json`, `local.settings.json`) are excluded and regenerated on import.

**Working with it.** Workspace and Git changes don't sync automatically after the first connection. Deploy to the connected workspace as usual (for example, with `rayfin up`), then open **Source control**, review the changes, and commit. Incoming changes from Git are applied the same way. Because the repository holds built packages, keep your application source in a separate repository or folder and treat the Git integration folder as generated output.

For more information, see [Configure Git integration for your Fabric app](source-control.md).

### Fabric deployment pipelines

Deployment pipelines promote the app definition between workspaces assigned to stages (for example, development, test, and production) from the Fabric UI or through the deployment pipelines APIs. Connectors, functions, and secret names are included. This approach fits teams who want release management without owning a build pipeline, and you can still automate it from Azure Pipelines or GitHub Actions through its APIs.

Plan for three manual steps:

- **Secrets.** Pipelines copy secret names, not values. After the first deployment to a stage, and whenever you add a new secret, set the values in that stage. Existing values in the target are kept. Until you set them, features that depend on the secret fail.
- **Environment-specific references.** Review connector workspace and item IDs and any absolute authentication redirect URIs; copying a definition doesn't guarantee that external dependencies are remapped.
- **Verification.** Open and test the app in the target workspace after every deployment.

Deployment pipelines follow a linear development-to-test-to-production structure and require pipeline permissions. Don't change the test content between validation and the production deployment without retesting.

For more information, see [Use Git integration with deployment pipelines](source-control.md#use-with-deployment-pipelines).

### Fabric item definition APIs

For custom automation, use **Get Item Definition** to export an app, **Create Item** with type `AppBackend` to create one from a definition, and **Update Item Definition** to apply a definition to an existing app. Definition parts are sent as Base64 payloads (YAML and JSON encoded as UTF-8 first; ZIP files from their raw bytes). These APIs operate only on the item: they don't create Git commits, sync a branch, or run a deployment pipeline, and you must handle long-running operations and permissions. Use them when you deploy to many workspaces or need orchestration the other options don't provide.

## Production safeguards

### Database schema changes

- `rayfin up` and `rayfin up db apply` refuse potentially destructive schema operations, such as dropping columns or tables, unless you pass `--force`.
- Never add `--force` to an automated production pipeline. Treat a detected destructive change as a blocker that needs human review and a migration plan.
- Run `rayfin up --dry-run --verbose` with the production target before deployment to validate inputs and workspace resolution. Separately review schema changes and their data impact; dry-run validation isn't a schema migration plan.
- Switching between SQL and PostgreSQL provisions a new database and keeps the old one. Migrating data is a deliberate, separate step.
- Back up and plan recovery for data independently. The CLI's protections don't make every schema edit safe, and no deployment mechanism restores data.

### Secrets and configuration

- Commit secret names in `rayfin.yml`; never commit values. Enable secret scanning and push protection in the repository.
- Resolve environment-specific values (workspace names, connections, feature flags) at deploy time from per-environment secrets or variables, never hard-coded.
- Confirm authentication settings and allowed redirect URIs in `rayfin.yml` before promoting. Deployed apps authenticate with Microsoft Entra ID through Fabric SSO, direct delegated Entra token exchange, or a handoff from an external parent portal. Email and password sign-in works only against a local backend. For details, see [Authentication for Fabric Apps](authentication.md).

### Identity and service principals

| Scenario | Status |
|---|---|
| Service principal deploys the app from CI/CD | Depends on your Rayfin CLI version; confirm that `rayfin login --service-principal` is supported in the version you pin |
| Service principal as the app's item identity or owner, calling downstream services that support service principals | Supported for services that accept service principals |
| Service principal requests a Rayfin or handoff token | Not yet available; the current path needs a broad permission, and a narrower one is being designed |
| Service principal signs in as an app user (for example, automated tests per role) | Not yet available; use dedicated test user accounts in an isolated test tenant if you must automate role-based UI tests |

Scope each deployment service principal to its own target workspaces, and rotate its client secret on a schedule.

### Security checks in the pipeline

Microsoft secures the managed Fabric Apps platform. Your team is responsible for the security of the application code and dependencies.

| Control | Suggested tooling | Gate |
|---|---|---|
| Static analysis | CodeQL for JavaScript and TypeScript | Pull request |
| Dependency scanning | Dependabot and the Dependency Review action, failing on high or critical findings | Pull request |
| Secret scanning | GitHub secret scanning with push protection | Push |
| Software bill of materials | SPDX or CycloneDX generated at build and attached to each release | Release |
| Dynamic testing and authorization tests | Authenticated end-to-end tests (for example, Playwright) plus negative tests that confirm users without the right role can't read or write protected data | Test stage |

Because every release has a pinned commit and an attached bill of materials, you can check a newly disclosed vulnerability against exactly what's running in each environment, patch it, and re-promote through the same pipeline.

### Versions and dependencies

Two change planes need separate handling. Microsoft manages the Fabric Apps platform. Your team manages the Rayfin SDK, CLI, and npm dependencies, and should:

- Pin SDK, CLI, and Node versions and commit the lockfile. Don't run `latest` in production.
- Upgrade through the normal development-to-test-to-production path, like any code change.
- Treat major versions (for example, the move from 1.x to 2.0) as a planned migration: read the release notes, run the provided upgrade prompt or tooling, and run full regression tests on authentication, connectors, functions, and data.
- Record per release the commit, SDK version, CLI version, Node version, and the Fabric resources and connectors in use. Support asks for this information first.
- Refresh agent instruction files with `npx rayfin init ai-files install` after an upgrade, rather than maintaining a diverging copy.

## Releases, rollback, and recovery

There's no single command to restore a previous deployment. Redeploy a known-good tagged release through the same production pipeline.

1. Tag every production release.
1. If release `v1.8` fails, run the production pipeline for tag `v1.7` against the same production workspace (with the same validation and approval steps).
1. Capture the failed run's log, deployment ID, and request IDs before retrying.

> [!IMPORTANT]
> Code rollback isn't data rollback. Redeploying an older commit doesn't reverse schema changes that `v1.8` applied or restore data it changed. Design schema changes to be backward compatible across at least one release (add before you remove), and keep a tested backup and restore procedure for the app's data.

## Team practices that scale

- **Govern the scaffold.** Start every app from the Rayfin scaffold, then layer a team starter repository with your folder conventions and committed agent instructions (for example, "preserve the scaffold; don't rename Rayfin-managed folders; place new code here"). Five developers asking an AI agent to build the same app shouldn't get five project structures.
- **Add structural checks in CI.** Lightweight checks that the expected folders, configuration, and lockfile exist catch drift early.
- **Use pull requests for everything.** Every change, including agent-generated code, reaches main only through a reviewed pull request with the security gates described earlier.
- **Keep the app thin.** Put governed measures and row-level security in the semantic model, reusable logic in User Data Functions, and only app-specific orchestration and external calls in app functions. Fewer moving parts make each release smaller and safer.

## Current gaps and workarounds

Fabric Apps is evolving quickly. The following items aren't available today and have no committed dates; check the Microsoft Learn documentation for updates.

| Need | Today | Workaround |
|---|---|---|
| Build once, promote the same packaged artifact without rebuilding | Each `rayfin up` builds from source; packaging for static artifact promotion isn't public | Pin dependencies and build from the same tagged commit in every stage |
| Native ALM that builds from source | Git integration and deployment pipelines move built definitions only | Use a CI/CD pipeline running the Rayfin CLI for code changes |
| Secret values carried across stages | Names only | Set values once per stage, and after adding new secrets |
| Service principal as an app user for automated role testing | Not available | Dedicated test users in an isolated test tenant, handled with care |
| One-command rollback | Not available | Redeploy the previous release tag through the pipeline |

## Production readiness checklist

- Separate development, test, and production workspaces exist, each with its own app item.
- Application source is in Git, with branch protection and required reviews on main.
- A CI/CD pipeline deploys with a workspace-scoped service principal, the pinned CLI version supports service principal sign-in, and the tenant setting for service principals is enabled.
- Production deploys require approval, run dry-run validation and a separate schema-change review first, and never use `--force`.
- Secret values are set in every stage; no secrets are in the repository.
- Connector IDs and redirect URIs are reviewed for each environment.
- SDK, CLI, Node, and npm dependencies are pinned, and the lockfile is committed.
- Security scanning and a bill of materials run on every release.
- Every production release is tagged, and the rollback runbook is rehearsed.
- Data backup and restore are tested separately from code deployment.

## Related content

- [Deploy a Fabric app with GitHub Actions](deploy-github-actions.md)
- [Manage dev and prod environments with the Rayfin CLI](dev-prod-workflow.md)
- [Configure Git integration for your Fabric app](source-control.md)
- [Authentication for Fabric Apps](authentication.md)
- [Rayfin CLI reference](cli-reference.md)
- [CI/CD workflow options in Fabric](../cicd/manage-deployment.md)
- [What is Microsoft Fabric Git integration?](../cicd/git-integration/intro-to-git-integration.md)
