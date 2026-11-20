---
title: Pricing for Fabric apps on capacity
description: Understand Fabric app pricing, capacity usage, and planned usage-based billing for site hosting and application telemetry.
ms.topic: concept-article
ms.reviewer: mksuni
ms.date: 11/20/2026
ai-usage: ai-assisted
---

# Pricing for Fabric apps on capacity

Fabric app pricing depends on your license and the type of workspace where you deploy the app. Power BI Pro uses per-user pricing, and capacity-backed apps use the capacity assigned to their workspace.

The capacity usage details in this article apply to apps deployed to Fabric F SKU capacity, Fabric trial capacity, or Power BI Premium P SKU capacity with Fabric enabled. They don't describe billing for the Microsoft-managed Power BI Pro experience.

For license requirements, feature limits, and sharing rules, see [Choose a licensing option for Fabric Apps](licensing.md).

## Compare pricing models

Use the pricing model that corresponds to the workspace or billing configuration your app uses. This page focuses on capacity-backed deployments. For Pro pricing, use the public purchase information linked in the following table.

| Deployment option | How pricing is measured | What you need |
| --- | --- | --- |
| Power BI Pro experience | Per licensed user | [Power BI Pro pricing](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing) |
| Capacity-backed app | CUs consumed from the workspace's assigned F SKU, trial, or Premium P SKU capacity | A Fabric license and a workspace assigned to supported capacity |

## How capacity billing works

For capacity-backed Fabric apps, billable operations performed by a Fabric app child service consume CUs from the Fabric capacity assigned to your workspace. Site hosting and application telemetry have [planned billing](#planned-billing-for-site-hosting-and-telemetry) that's separate from the existing service charges described below.

For this deployment path, your workspace must have Fabric F SKU capacity, an active Fabric trial capacity, or Power BI Premium P SKU capacity with Fabric enabled assigned. A Fabric user license alone doesn't provide capacity. During a trial, usage is subject to trial limits; continued use after the trial requires assigning the workspace to paid capacity.

CU consumption is tracked in the [Microsoft Fabric Capacity Metrics app](/fabric/enterprise/metrics-app) where you can monitor usage per item and per operation.

## What consumes capacity

A Fabric app uses four Fabric services that consume CUs:

- [SQL Database](#sql-database)
- [GraphQL API](#graphql-api)
- [Fabric User Data Functions](#fabric-user-data-functions)
- [OneLake storage (static content)](#onelake-storage-static-content)

### SQL Database

The SQL Database child item consumes CUs for compute and storage.

| Operation | What it covers | Billing meter | Type |
| --- | --- | --- | --- |
| **SQL Usage** | Compute for all SQL queries, modifications, and data processing - includes queries from your application's GraphQL API and any queries you run in the Fabric portal query editor | SQL database in Fabric Capacity Usage CU | Interactive |
| **Allocated SQL Storage** | Dynamically allocated storage for tables, indexes, transaction logs, and metadata. Fully integrated with OneLake. | SQL Storage Data Stored | Background |

One Fabric CU equals 0.383 SQL database vCores.

### GraphQL API

Every GraphQL query (read) and mutation (write) made by your application's `RayfinClient` consumes CUs.
The consumption rate is ten CUs per hour of request and response processing time.

| Operation | What it covers | Billing meter | Type |
| --- | --- | --- | --- |
| **Query** | Compute for all GraphQL queries (reads) and mutations (writes) performed by API clients against your data models | API for GraphQL Query Capacity Usage CU | Interactive |

For more details, see [Fabric API for GraphQL](/fabric/enterprise/fabric-operations#fabric-api-for-graphql) in the Fabric operations documentation.

### Fabric User Data Functions

The [Functions feature in Fabric Apps](functions.md) uses the following [Fabric User Data Functions](https://aka.ms/ms-fabric-functions-docs) meters for capacity-backed deployments.

Operations are initiated by requests from the Fabric portal, other Fabric items, or client applications. Charges cover function execution, internal storage of function metadata in OneLake, and associated OneLake operations. Metadata storage charges apply even if you don't run a function.

| Operation | Description | Item | Azure billing meter | Type |
| --- | --- | --- | --- | --- |
| **User Data Functions Execution** | Compute charge for running a function in a User Data Functions item in response to a request from the Fabric portal, another Fabric item, or an external application | User Data Functions | User Data Function Execution (CU/s) | Interactive |
| **User Data Functions Portal Test** | Compute charge for testing a function in a User Data Functions item in **Develop mode**. Each test session has a minimum duration of 15 minutes. | User Data Functions | User Data Function Execution (CU/s) | Interactive |
| **User Data Functions Static Storage** | Storage of internal function metadata in a service-managed OneLake account, calculated from the compressed size of the User Data Functions item metadata. This charge applies when you create the item, even if you don't use it. | OneLake Storage | OneLake Storage | Background |
| **User Data Functions Static Storage Read** | Read of internal function metadata in a service-managed OneLake account each time a function runs after a period of inactivity | OneLake Read Operations | OneLake Read Operations | Background |
| **User Data Functions Static Storage Write** | Writes and updates of internal function metadata in a system-managed OneLake account each time the User Data Functions item is published | OneLake Write Operations | OneLake Write Operations | Background |
| **User Data Functions Static Storage Iterative Read** | Reads of internal function metadata in a service-managed OneLake account each time User Data Functions are listed | OneLake Iterative Read Operations | OneLake Iterative Read Operations | Background |
| **User Data Functions Static Storage Other Operations** | Other storage operations on function metadata in a service-managed OneLake account | OneLake Other Operations | OneLake Other Operations | Background |

### OneLake storage (static content)

When static hosting is enabled, your built frontend assets (HTML, CSS, JS) are stored in OneLake and served from a Fabric Apps hosting URL. The storage and read operations apply whether you configure protected or public asset access.
OneLake storage and the read/write operations to serve content consume CUs.

| Operation | What it covers | Billing meter | Type |
| --- | --- | --- | --- |
| **OneLake Read** | Read operations when serving static content to end users | OneLake Read Operations Capacity Usage CU | Background |
| **OneLake Write** | Write operations when deploying or updating static content via `rayfin up` | OneLake Write Operations Capacity Usage CU | Background |
| **OneLake Storage** | Storage of static content files in OneLake | OneLake Storage | Background |

## Planned billing for site hosting and telemetry

Site hosting (static hosting) and application telemetry will have usage-based billing. These additional charges aren't in effect yet. Existing charges for SQL database in Fabric, GraphQL API, User Data Functions, and OneLake continue to apply as described in this article.

### Site hosting (static hosting)

[Site hosting](hosting.md) serves your app's built frontend assets, such as HTML, CSS, and JavaScript, from a Fabric Apps hosting URL. The hosting service currently has no additional charge during preview.

Future site hosting billing is based on the following usage:

| Billing dimension | What it covers |
| --- | --- |
| Requests | Requests to the site hosting service for your app's static content. |
| Data transferred | The volume of data transferred when the site hosting service serves your app's static content. |

These hosting charges are separate from the [OneLake storage and operations](#onelake-storage-static-content) charges. Don't use the OneLake meters as estimates of the future site hosting charges.

### Application telemetry

[Application telemetry](app-metrics.md#collect-application-telemetry) is an optional capability that uses Application Insights to collect application events and diagnostic logs. Enable and deploy telemetry for your app to collect the signals you need.

Future telemetry billing is based on the volume of telemetry data ingested, measured in gigabytes (GB), rather than the number of telemetry queries. This billing applies to application telemetry, not the built-in App Metrics charts.

For setup, collection, querying, and disabling instructions, see [App Metrics and application telemetry](app-metrics.md).

### Billing availability

Billing rates and start dates for site hosting and application telemetry will be communicated before billing begins. Don't assume that the two capabilities will start billing on the same date.

## Related content

- [Choose a licensing option for Fabric Apps](licensing.md)
- [Static content hosting for Fabric Apps](hosting.md)
- [App Metrics and application telemetry](app-metrics.md)
- [Fabric operations](../enterprise/fabric-operations.md)
- [Microsoft Fabric Capacity Metrics app](../enterprise/metrics-app.md)
- [Deploy a Fabric Apps project to Fabric](deploy-app.md)
