---
title: Use Functions in Fabric Apps
description: Learn how to add server-side TypeScript functions to a Fabric app, run them locally, and deploy them to Microsoft Fabric.
ms.reviewer: mksuni
ms.topic: how-to
ms.date: 11/14/2026
ai-usage: ai-generated
---

# Use Functions in Fabric Apps

Functions are TypeScript functions that run on the server inside your Fabric app. Use functions for logic that must not run in the browser, such as working with secrets, accessing privileged data, and calling downstream services with the app identity.

Each function is registered with a name and exposed as a callable HTTP endpoint. Your React frontend calls the function through the typed Rayfin client, so you don't need to implement requests, routing, or token handling.

## When to use a function

Use a Rayfin Function to:

- Call an external API with an application token. Examples include Azure AI Foundry, Azure DevOps, Fabric, Azure Storage, and Azure Key Vault.
- Read or write the app's database with server-enforced row-level security.
- Run arbitrary T-SQL against the app's database from trusted server-side code when the data service uses the `mssql` dialect.
- Keep API keys, model deployment names, and other secrets out of client code.
- Run orchestration, such as fan-out calls, aggregation, or AI prompting, close to the data.

## Prerequisites

Before you begin, install or create the following resources:

- Node.js 20 or later and npm.
- A Fabric app scaffold created with the Rayfin CLI.
- [Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools), which the local functions host uses for debugging.

Install Azure Functions Core Tools version 4:

```powershell
npm install --global azure-functions-core-tools@4
```

## Create an app with functions

Scaffold an app and initialize its functions project:

```powershell
npm create @microsoft/rayfin@latest

cd my-app

npx rayfin functions init

```

The `rayfin functions init` command adds the functions project, its TypeScript configuration, and a starter function file to the existing app.

## Build the app with GitHub Copilot

The scaffold includes the GitHub Copilot instructions and skills needed to work with the project. Open the project in Visual Studio Code, and describe the app you want to build in GitHub Copilot Chat.

For example, use the following prompt to build an AI pull request review assistant:

```text
Build an app that helps business analysts track sales performance across
regions. Show key metrics, let analysts ask questions about trends, and
use Functions to securely retrieve data from our sales API with application
authentication.
```

GitHub Copilot can generate and update the required files and components. You can also ask the agent to run the app, debug functions locally, and deploy the app.

## Understand the project layout

The default `blankapp` scaffold resolves to Universal App, an npm workspace. The functions initializer updates `rayfin/rayfin.yml` and selects the package location in this order: `--path`, an existing `services.functions.path`, an existing `rayfin/functions` directory, a detected workspace location, or the flat `rayfin/functions` default.

For a new Universal App with `packages/*` workspaces, the detected location is `packages/functions`. After Functions initialization and opting into Data, the layout resembles:

```text
my-app/
├── rayfin/
│   ├── rayfin.yml
│   └── .env
└── packages/
    ├── frontend/
    │   └── src/
    ├── data/
    │   └── src/index.ts
    ├── shared/
    │   └── src/index.ts
    └── functions/
        ├── package.json
        ├── tsconfig.json
        └── src/
            ├── function_app.ts
            └── types.ts
```

The files serve the following purposes:

| Path | Purpose |
| --- | --- |
| `rayfin/rayfin.yml` | Configures authentication, data, functions, and static hosting services. |
| `packages/data/src/` | Contains decorated runtime entities and their schema registration. Data is opt-in. |
| `packages/shared/src/` | Contains record contracts and schema types shared with the frontend. |
| `packages/functions/package.json` | Defines dependencies and build scripts for Functions. |
| `packages/functions/tsconfig.json` | Configures the TypeScript build for Functions. |
| `packages/functions/src/function_app.ts` | Contains function implementations. |
| `packages/functions/src/types.ts` | Contains generated `AppFunctionsSchema` types. Don't edit this file manually. |
| `packages/frontend/src/` | Contains the frontend and typed client calls. |

Flat templates remain valid: they can use root `src/`, `rayfin/data/`, and `rayfin/functions/`. Follow your configured paths rather than creating duplicate packages. To choose a Functions location explicitly, run `npx rayfin functions init --path packages/functions`.

When you enable functions, `rayfin/rayfin.yml` includes the functions service:

```yaml
services:
  functions:
    enabled: true
    path: packages/functions
    auth:
      type: application
    buildCommand: npm run build
```

## Application authentication

Enabled Functions require explicit application authentication in `rayfin/rayfin.yml`:

```yaml
services:
  functions:
    enabled: true
    auth:
      type: application
    buildCommand: npm run build
```

New Functions scaffolds set `auth.type: application`.

Disabled Functions can omit `auth`. However, if you supply `auth`, it must include:

```yaml
auth:
  type: application
```

A full `npx rayfin up` and the normal `npx rayfin dev` flow validate this setting before applying project settings to either the Fabric or Docker backend.

Run a full `npx rayfin up` to apply the YAML authentication mode to an existing remote app.

### Authentication paths used by deployed Functions

Deployed Functions use separate authentication paths:

| Access path | Credential | Identity and permissions |
| --- | --- | --- |
| External connections through `ctx.Tokens.*` | Platform-provided resource token | Application identity and its permissions on the external resource |
| Rayfin DB through `ctx.getDataClient()` | Invocation's Rayfin token | Caller's identity and permissions on the Rayfin DB |
| Raw SQL through `ctx.sql` | Platform-authorized function invocation | App database identity; enforce caller authorization in your function |

For current Fabric apps, the application identity is the owner of the BaaS item.

External connections therefore use the item owner's permissions, not the permissions of the app user who invokes the function. Grant the app identity the permissions required by every external resource and API called by the Functions code.

Declaring an audience or deploying Functions doesn't grant the app identity permissions to an external resource.

App sign-in and authorization to invoke a function are separate from the app identity's access to external resources.

Entity operations through `ctx.getDataClient()` use the Rayfin token and preserve the caller's identity and database permissions. Setting `services.functions.auth.type: application` doesn't switch these operations to the application identity. Raw SQL uses a separate access path described in [Run SQL against the app database](#run-sql-against-the-app-database).

For audience declarations, resource tokens, permissions, and local development behavior, see [Connect Functions to external resources](functions-connect-external-resources.md).

## Run SQL against the app database

Use `ctx.sql` in a function to run T-SQL against your app's built-in `mssql` database. To connect to an external SQL resource instead, use `ctx.Tokens.Sql` as described in [Connect Functions to external resources](functions-connect-external-resources.md).

> [!IMPORTANT]
> Raw SQL from Functions supports only the `mssql` dialect. For PostgreSQL apps, use `ctx.getDataClient()` for supported entity operations.

Enable the Data and Functions services. Import `WithSql` from `@microsoft/fabric-user-data-functions` and annotate the function's context with `RayfinContext<...> & WithSql`. The deployment process uses this annotation to enable SQL access for the function.

> [!WARNING]
> Raw SQL runs with the app database identity, not the caller's entity permissions. It doesn't apply the entity `@role` rules or row policies used by `ctx.getDataClient()`. Authorize the caller and restrict the rows and operations in your function before issuing SQL. Never accept an arbitrary SQL statement from the frontend.

The following example queries and updates the `dbo.Todos` table from [Define data models](data-models.md). Before using it, add authorization checks for the caller and requested records.

Add the functions to `src/function_app.ts` in your Functions package. If the file already declares `udf`, reuse that instance and merge the imports:

```typescript
import {
  UserDataFunctions,
  type RayfinContext,
  type SqlExecuteResult,
  type SqlQueryResult,
  type WithSql,
} from '@microsoft/fabric-user-data-functions';

const udf = new UserDataFunctions();

udf.func(
  'findTodos',
  async (
    ctx: RayfinContext<Record<string, never>> & WithSql,
    title: string,
  ): Promise<SqlQueryResult> => {
    return ctx.sql.query(
      'SELECT TOP (20) [id], [title] FROM [dbo].[Todos] WHERE [title] = @title',
      { title },
    );
  },
  [],
);

udf.func(
  'renameTodo',
  async (
    ctx: RayfinContext<Record<string, never>> & WithSql,
    id: string,
    title: string,
  ): Promise<SqlExecuteResult> => {
    return ctx.sql.execute(
      'UPDATE [dbo].[Todos] SET [title] = @title WHERE [id] = @id',
      { id, title },
    );
  },
  [],
);
```

Use named parameters such as `@id` and `@title` for values. Don't concatenate user input into SQL. Keep table names, column names, and operations fixed or validate them against an allow list.

`query()` returns `columns` metadata and positional `rows` arrays aligned with those columns. `execute()` returns `rowsAffected`. These methods differ by response shape, not permissions: `query()` isn't a read-only security boundary.

Select only the columns you need and bound the number of rows. Queries that exceed the service's row or response-size limits fail rather than returning truncated results. SQL failures throw errors; handle expected failures explicitly and propagate unexpected ones.

## Run the app locally

From the app's root folder, sign in:

```powershell
cd my-app
npx rayfin login

```

Start the frontend and the local functions host:

```powershell
npm run dev
```

In a functions-enabled project, `npm run dev` maps to `rayfin dev`. This command applies the schema, starts the local functions host, and starts the Vite development server. Open the local URL printed in the terminal, and keep the terminal running while you develop and debug the app.

To start only the functions host, for example when you run the frontend separately, use the following command instead:

```powershell
cd my-app
npx rayfin dev functions apply
```

## Deploy to Fabric

Deploy the app's data, static site, and functions:

```powershell

npx rayfin up --workspace <workspace-name>
```

Replace `<WORKSPACE>` with the name of the target Fabric workspace.

## Add functions to an existing app

From the root of an existing Fabric app, enable the feature and initialize the functions project once:

```powershell

npx rayfin functions init
```

After initialization, add implementations to `src/function_app.ts` inside the configured Functions package (`packages/functions` for a new Universal App, or `rayfin/functions` for a flat app).

## Limitations

- **Function ownership**: Only the owner of the user data functions item can modify and publish the Functions code.
- **Publishing cooldown**: Wait at least two minutes after publishing before publishing again. This cooldown applies when publishing from the Functions in-browser portal, the user data functions Visual Studio Code extension, the Git import action, or deployment pipelines.
- **Deployment package size**: The Functions ZIP file can't exceed 30 MB.
- **Request payload size**: The user data functions service documents a 4 MB maximum for all request parameters combined. This limit is expected to apply to Rayfin Functions, but hasn't been verified.
- **Execution timeout**: A function can run for up to 240 seconds.
- **Invocation log retention**: Historical invocation logs are retained for 30 days by default.
- **Application identity**: The application identity is currently the owner of the BaaS item.

For regional availability requirements and more details about user data functions limitations, see [Service details and limitations of Fabric user data functions](../data-engineering/user-data-functions/user-data-functions-service-limits.md#limitations).

## Related content

- [Define dynamic authentication claims](dynamic-claims.md)
- [Migrate from SDK 1.x to 2.x](migrate-sdk-2.md)
- [Understand the Fabric Apps project structure](project-structure.md)
- [Authentication for Fabric Apps](authentication.md)
- [Connect Functions to external resources](functions-connect-external-resources.md)
- [Manage function secrets](manage-function-secrets.md)
- [Deploy a Fabric app to Fabric](deploy-app.md)
- [Rayfin CLI reference](cli-reference.md)
