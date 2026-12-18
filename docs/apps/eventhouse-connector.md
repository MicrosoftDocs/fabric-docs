---
title: Create an app with the eventhouse connector (preview)
description: Create a Microsoft Fabric app that queries an Eventhouse KQL database through saved, parameterized queries and visualizes results in interactive dashboards.
author: billmath
ms.author: billmath
ms.reviewer: mksuni
ms.service: fabric
ms.subservice: fabric-apps
ms.topic: how-to
ms.date: 12/15/2026
ai-usage: ai-generated
ms.custom: msecd-doc-authoring-1030
#customer intent: As an app developer, I want to connect a Fabric app to Eventhouse so that app viewers can explore approved event data through parameterized queries.
---

# Create an app with the eventhouse connector (preview)

The eventhouse connector for Fabric Apps is in preview. In this walkthrough, you add the connector to a Microsoft Fabric app, save a parameterized query, and visualize events, logs, or telemetry from a KQL database in interactive dashboards.

The app runs saved queries with the app owner's source permissions. Viewers need access to the app, but don't need access to the source KQL database.

## Prerequisites

- [Node.js 20 or later](https://nodejs.org/).
- A Rayfin CLI version that includes the Eventhouse connector. To check, run `npx rayfin connector types --json` and look for `eventhouse`.
- A Fabric workspace with assigned Fabric capacity and at least the **Contributor** role to create and deploy the app.
- Ask your Fabric administrator to confirm that **Enable Fabric App Items (preview)** is turned on for you. See the [Fabric tenant settings index](../admin/tenant-settings-index.md).
- A KQL database in Fabric, and permission for the app owner to read its source data.
- The workspace ID and the KQL database item ID.
- Source data in your KQL database, with the table and column names needed to answer your app's questions. Use your own schema; no specific sample dataset is required.

You can create the app in Fabric UI or with the Rayfin CLI. To start in Fabric UI, follow [Create an app from the Fabric portal](create-app.md#create-an-app-from-portal). Then run the project setup command shown in the portal and open the generated project folder. Continue with the coding-agent or manual connector setup in this article; you don't need to create another app.

## How the connector works

The app stores reviewed KQL queries in its connector configuration. After deployment, app code selects a saved query by its `queryId` and supplies parameter values. App code doesn't supply query text, a cluster address, or a database.

The connector runs every saved query with the app owner's identity. The app owner is the owner of the app item in Fabric. Source permissions and row-level security are evaluated for the app owner.

> [!WARNING]
> Saved queries run as the app owner, not the viewer. Source row-level security is evaluated for that identity. Don't expose a query unless every viewer who can invoke it is intended to receive its results. A user-supplied filter doesn't enforce per-user data isolation.

## Build the app with a coding agent

The default app template includes instructions and skills for coding agents. Use an agent to add the connector and build an app for your data. If you prefer to configure the app yourself, use the manual instructions starting with [Create the app and add the connector](#create-the-app-and-add-the-connector).

1. If you don't already have a local app project, create one with the CLI and change to its directory. If you started in Fabric UI, use the portal-provided project setup command instead, then open the generated project folder:

   ```bash
   npm create @microsoft/rayfin@latest my-app
   cd my-app
   ```

1. Open the project in your coding agent.

1. Use this prompt as a starting point. Replace the placeholders with your database, workspace, and app requirements:

   ```text
   Add an Eventhouse connector to my KQL database <database-name> in the workspace <workspace-name>.
   Then build an interactive dashboard that answers <questions-to-answer> using my data.

   Before editing:
   1. Read the repository instructions, skills, and installed package guides.
   2. Find the KQL database with rayfin connector search. If more than one item
      matches, ask me which one to use. Don't guess an ID.
   3. Confirm the source table and column names with me before you write saved KQL.

   Requirements:
   - Add the connector with rayfin connector add --type eventhouse and only the
     executeQuery operation. Install the connector packages into the front-end
     workspace, as the template instructions say.
   - Save each query that the app needs as a parameterized saved query in
     rayfin/rayfin.yml. Keep the queryServiceUri and database values that the
     CLI wrote.
   - Call saved queries by queryId, and pass user input only as parameters. Don't
     send raw KQL, a cluster address, or a database from app code.
   - Keep filtering, aggregation, and row limits in the saved KQL. Don't write
     union *, search, or table(parameter) queries.
   - Keep the existing Fabric sign-in flow. Don't add credentials, another
     authentication flow, or direct Kusto API calls.
   - Choose visualizations that answer my questions using the returned columns
     and rows.
   - Include loading, empty, and error states. Show the client request ID in
     error details. Don't replace a failed query with mock data.
   - After rayfin up, test every saved query once through the deployed app.
   - If the eventhouse connector type isn't available, or a command returns
     FEATURE_NOT_ENABLED, stop and tell me.

   Make the changes, run the project's existing validation commands, and report
   the results.
   ```

1. Review the generated app, its saved queries, and its validation results. Complete the checks in [Deploy and verify the app](#deploy-and-verify-the-app).

## Create the app and add the connector

Use this manual alternative to create a Fabric Apps project and add the KQL database that contains your app's data. If you used the coding-agent flow, you don't need to repeat the setup.

1. If you don't already have a local app project, create one with the CLI and change to its directory. If you started in Fabric UI, use the portal-provided project setup command instead, then open the generated project folder:

   ```bash
   npm create @microsoft/rayfin@latest my-app
   cd my-app
   ```

1. Add connector support to the app:

   ```bash
   npm run pack:add -- connectors
   ```

1. If you don't know the KQL database item ID, list the KQL databases in the workspace:

   ```bash
   npx rayfin connector search --workspace-id <workspace-id> --type eventhouse --json
   ```

1. Add the KQL database as a connector named `telemetry`:

   ```bash
   npx rayfin connector add --type eventhouse --workspace-id <workspace-id> --item-id <kql-database-item-id> --name telemetry --operations executeQuery
   ```

   The command adds the connector to `rayfin/rayfin.yml`, registers it in the app client, and prints an `npm install` command for the connector packages. It reads the Query URI of the KQL database from Fabric and writes the query target for you.

1. Install the connector packages into the front-end workspace, with the versions that the CLI printed:

   ```bash
   npm install -w @rayfin-app/frontend @microsoft/rayfin-connector-eventhouse@<version> @microsoft/rayfin-connectors@<version>
   ```

## Save a parameterized query

The `connector add` command writes the connector entry with an empty `queries` map. Add each query that the app runs under `queries`. Until you save at least one query, every call fails with `QUERY_POLICY_REQUIRED`.

The configuration example uses placeholders for your source schema. Before you save or deploy it, replace:

- `<table-name>` with a table in your KQL database.
- `<filter-column>` with a string column to filter.
- `<category-column>` with a column to group results by.

The connector name `telemetry` and saved-query ID `filteredData` are example names, not built-in resources. If you change them, use the same names in the configuration and app code.

1. Add the saved query to the `telemetry` connector entry in `rayfin/rayfin.yml`:

   ```yaml
   connectors:
     - name: telemetry
       type: eventhouse
       version: "1"
       config:
         workspaceId: "<workspace-id>"
         itemId: "<kql-database-item-id>"
       auth:
         type: application
       operations:
         - name: executeQuery
       additionalPayload:
         queryServiceUri: "https://<cluster>.kusto.fabric.microsoft.com"
         database: "<kql-database-item-id>"
         queries:
           filteredData:
             operation: executeQuery
             text: |
               declare query_parameters(filterValue:string);
               <table-name>
               | where <filter-column> == filterValue
               | summarize RecordCount = count() by <category-column>
               | top 10 by RecordCount desc
             parameters:
               filterValue: string
   ```

   Keep the `queryServiceUri` and `database` values that the CLI wrote. This example filters and aggregates in Kusto, and returns at most 10 rows.

1. Confirm that the table and columns exist and that the query answers your app's question. Replace the example KQL and parameter declarations as needed for your schema.

1. Follow these rules for each saved query:

   - The key, such as `filteredData`, is the `queryId` that app code uses.
   - Declare each parameter in the KQL text with `declare query_parameters(...)` and in the `parameters` map, with the same name and type. Use `parameters: {}` when the query has no parameters.
   - The parameter types are `string`, `long`, `real`, `bool`, `datetime`, `guid`, `timespan`, and `dynamic`.
   - App code must supply exactly the declared parameters. A value can't be `null`.
   - Keep each saved query small and bounded. Put filtering, aggregation, and row limits in the saved KQL.

For supported query operations, metadata access, and restrictions, see [Eventhouse capabilities and limitations](connectors.md#eventhouse-capabilities-and-limitations).

## Load and display query results

Call the saved query after the viewer signs in. Check the normalized result before you display data.

1. Create a function that calls your saved query. This example calls the `filteredData` query configured in [Save a parameterized query](#save-a-parameterized-query):

   ```typescript
   // packages/frontend/src/features/telemetry/loadQueryResults.ts
   import { toQueryResult } from '@microsoft/rayfin-connector-eventhouse';
   import { getRayfinClient } from '../../lib/rayfin-client';

   export async function loadQueryResults(filterValue: string) {
     const client = await getRayfinClient();
     const clientRequestId =
       `KPC.rayfin_eventhouse_v1;${crypto.randomUUID()}`;

     const response = await client.connectors.telemetry.executeQuery({
       queryId: 'filteredData',
       parameters: { filterValue },
       clientRequestId,
     });

     const result = toQueryResult(response, { clientRequestId });

     if (result.status === 'error') {
       throw new Error(
         `${result.error.message} Client request ID: ${clientRequestId}`
       );
     }

     return result.tables;
   }
   ```

   `getRayfinClient` is the client accessor in the default app template. If your project creates the client in another way, use that client.

1. Call the function with a filter value from your source data. Use the returned column definitions and row arrays to build visualizations for your dashboard. A response can contain more than one table.

1. Show loading, empty, and error states. A refused query rejects before `toQueryResult` runs. To include the request ID in the caller's diagnostics, replace the `const response = ...` statement in `loadQueryResults` with this version. It preserves the connector's `serverErrorCode` and original error. Don't replace a failed query with sample data.

   ```typescript
   const response = await client.connectors.telemetry.executeQuery({
     queryId: 'filteredData',
     parameters: { filterValue },
     clientRequestId,
   }).catch((cause: unknown) => {
     const serverErrorCode =
       typeof cause === 'object' && cause !== null && 'serverErrorCode' in cause
         ? cause.serverErrorCode
         : undefined;
     const message = cause instanceof Error ? cause.message : 'Eventhouse query failed.';
     throw Object.assign(new Error(`${message} Client request ID: ${clientRequestId}`), {
       cause, clientRequestId, serverErrorCode,
     });
   });
   ```

`clientRequestId` is optional. If you omit it, the `eventhouse()` runtime generates one. The response doesn't contain the ID, so generate it in your code when you want to show it in diagnostics.

## Deploy and verify the app

Deploy the app and connector configuration, and then test both the source results and the viewer experience.

1. Deploy the app:

   ```bash
   npx rayfin up
   ```

   Connector calls run only against a deployed app. Deploy again after each change to the saved queries.

1. Open the deployed app and sign in. Test every saved query with parameter values that have known source data, and compare the results with the same KQL in the source database.

1. Verify that filters, row limits, dashboard visualizations, and empty and error states behave as expected.

1. Test with the intended app viewers, including a viewer without source database access. Confirm that every saved query exposes only data intended for those viewers. Don't treat a parameterized filter as an access control.

1. Review query load before you share the app broadly. Viewer queries consume Eventhouse capacity. The connector doesn't provide a rate limit, and a call ends after 5 minutes at most.

Workspace users with at least the **Contributor** role can change saved queries. Repeat these checks after each change.

> [!NOTE]
> Deployment doesn't validate the saved queries. The connector validates them when a query runs. One invalid saved query makes every query on that connector fail.

## Security considerations

Review these points before you share the app:

- **Every saved query is available to all signed-in app viewers.** The connector doesn't check which viewer calls a saved query.
- **Parameters aren't a security boundary.** A signed-in viewer can call a saved query with any parameter values. Don't use a parameter, such as a user ID, to limit what a viewer can see.
- **Broad queries expose everything.** Don't save `union *`, `search`, or `table(<parameter>)` queries. They let every signed-in viewer read everything that the app owner can read in the database.
- **Metadata commands show schema names.** Enable `executeCommand` only when the app needs it.

> [!WARNING]
> Don't add an Eventhouse connector to an app that allows [anonymous data access](anonymous-data-access.md). The connector treats every call that reaches it as a call from a signed-in user.

## Troubleshoot the connection

| Symptom | What to check |
| --- | --- |
| `connector add` doesn't accept the `eventhouse` type | Run `npx rayfin connector types --json`. If it doesn't list `eventhouse`, update the Rayfin CLI to the latest version. |
| `rayfin up` or a call returns `FEATURE_NOT_ENABLED` | The connector isn't available in your region or workspace yet. |
| `client.connectors` doesn't exist in the app | Run `npm run pack:add -- connectors`, and install the connector packages into the front-end workspace. |
| Every call fails with `QUERY_POLICY_REQUIRED` | The connector has no saved query. Save at least one query, and deploy again. |
| The saved-query policy is rejected | Correct the saved query that the error names, and deploy again. One invalid saved query makes every query on that connector fail. |
| A query ID or parameter is rejected | Use an existing saved `queryId`, and supply exactly the declared parameters with matching names and types. |
| A call fails with a generic error | Some Kusto errors reach the app as a generic failure. Run `.show queries` in the KQL database to see the failure reason. Run it as the app owner, or ask a database admin. |
| The source returns an access error | Check the app owner's permissions on the KQL database. The connector doesn't use the viewer's source identity. |
| A query references another cluster or an external service | Cross-cluster `cluster()` queries and external callouts aren't supported. For data in different eventhouses, use separate connectors and combine the results in app code. |
| A changed saved query doesn't take effect | After `rayfin up`, the service can use the previous saved queries for a short time. Wait, and then test again. |
| A query returns no rows | Run the saved KQL in the KQL database with the same parameter values, and check the source data. |

## Related content

- [Connect Fabric Apps to Fabric data](connectors.md)
- [Create an app connected to a semantic model](data-apps-template.md)
- [Deploy a Fabric app to Fabric](deploy-app.md)
- [Anonymous data access in Fabric apps](anonymous-data-access.md)
