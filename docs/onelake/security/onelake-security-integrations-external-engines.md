---
title: Integrate a third-party engine with OneLake security (preview)
description: Learn how to integrate your query engine with OneLake security and migrate to the Get Principal Access Records API.
ms.reviewer: aamerril # Product team ms alias(es)
# author: Do not use - assigned by folder in docfx file
# ms.author: Do not use - assigned by folder in docfx file
ms.topic: how-to
ms.custom:
ms.date: 12/09/2026
ai-usage: ai-assisted
#customer intent: As a third-party engine developer, I want to integrate my query engine with OneLake security so that I can enforce row-level and column-level security when querying data stored in OneLake.
---

# Integrate a third-party engine with OneLake security (preview)

This article describes how third-party engine developers can integrate with OneLake security to query data from OneLake while enforcing row-level security (RLS) and column-level security (CLS). The integration uses the **authorized engine model**, where your engine reads data directly from OneLake and enforces security policies in its own compute layer.

> [!IMPORTANT]
> The legacy **Get authorized access for a principal** API (`securityPolicy/principalAccess`) is deprecated and will be completely disabled on **July 1, 2027**. Migrate all integrations to [Get Principal Access Records](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records) before that date. This migration requires updating authentication, request parameters, response processing, and caching. The [deprecated API contract](./authorized-access-for-principal-reference.md) remains available for existing integrations.

> [!NOTE]
> Get Principal Access Records is in preview. This article uses the new API throughout. For the current contract and preview status, see the [API reference](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records).

## Overview

OneLake security defines fine-grained access control policies&mdash;including table-level, row-level, and column-level security&mdash;once in OneLake. Fabric engines like Spark and the SQL analytics endpoint enforce these policies at query time. OneLake blocks unauthorized external file reads so that users can't bypass these policies.

The **authorized engine model** lets you register a dedicated identity (service principal or managed identity) with unrestricted data access. Your engine uses this identity to:

1. Read the raw data files from OneLake.
1. Fetch the querying user's effective access by calling [Get Principal Access Records](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records).
1. Enforce the returned access decisions, row constraints, and column constraints in its own query execution layer.
1. Return only permitted data to the end user.

Your engine is responsible for enforcing the returned policies, including when it serves results from a cache.

## Migrate from the deprecated API

Complete the migration before **July 1, 2027**. After the legacy API is disabled, integrations that still call it can no longer retrieve access metadata through that endpoint. Don't fall back to returning unfiltered data if a request fails.

| Area | Deprecated API | Get Principal Access Records |
| --- | --- | --- |
| Endpoint | OneLake DFS `securityPolicy/principalAccess`. | Fabric REST `principalDataAccessRecords`. |
| Item identifier | `artifacts/{artifactId}` in the URL. | `items/{itemId}` in the URL. Use the same Fabric item ID. |
| Token scope | `https://storage.azure.com/.default`. | `https://api.fabric.microsoft.com/.default`. Keep the storage token for OneLake data reads. |
| Request parameters | JSON body on a GET request. | Query parameters on a GET request, with no request body. |
| Target principal | Required `aadObjectId`. | `principalId`. Always specify the end user's object ID when querying on their behalf. If omitted, the API evaluates the caller. |
| Root path | Required `inputPath`. | Optional `rootPath`: `Tables` or `Files`. If omitted, results cover the entire item. |
| Table expansion | Per-table entries in the legacy response. | Use `rootPath=Tables&expandTables=true` for individual `ExpandedTable` entries. Otherwise, table entries can represent a table, schema, or root path. |
| Page size | `maxResults`, default 500. | `pageSize`, default 500 and maximum 1,000. Larger values are clamped to the maximum. |
| Continuation | `continuationToken` in the request body. | `continuationToken` in the query string; responses also provide `continuationUri`. |
| Response paths | For example, `Tables/dbo/Customers`. | For example, `/Tables/dbo/Customers`. Update path comparisons. |
| RLS and CLS | `rows` and `columns` on each table entry. | `rowsConstraint` and `columnConstraints` on `ExpandedTable` entries. Nonexpanded `Table` entries use grouped `rows` and `columns` collections with a different structure. |
| Access decisions | `Permit` entries. | `Permit` and `Deny` entries, with a `type` discriminator. Don't treat every returned path as an access grant. |
| Cache validation | Body-level `identityETag` and `metadataETag`. | A response-header `ETag` representing the computed access state. |

Use the [new API reference](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records) as the source of truth for request and response definitions. Don't send legacy request fields or parse the new response with legacy models.

## Prerequisites

Before you start integrating, make sure you have the following:

- A Microsoft Entra service principal or managed identity for your engine.
- The **Service principals can call Fabric public APIs** tenant setting enabled for the engine's service principal. Ask a Fabric administrator to enable the setting and include the service principal in an allowed security group. Workspace membership alone doesn't enable app-only Fabric REST calls. For more information, see [Developer tenant settings](../../admin/service-admin-portal-developer.md#service-principals-can-call-fabric-public-apis).
- The **Member** or **Admin** workspace role for the engine identity in the target workspace. This role lets the engine query another principal's effective access and read the raw data.
- A Fabric item (eventhouse, lakehouse, mirrored database, or mirrored catalog) with [OneLake security enabled](./get-started-security.md).
- OneLake security roles [configured](./create-manage-roles.md) on the item with the RLS or CLS policies you want to enforce.
- Unrestricted read access for the engine identity to the tables it reads. RLS or CLS restrictions on that identity prevent it from reading all the data needed for enforcement.

The API also lets workspace **Viewer** and **Contributor** identities query their own effective access. That capability doesn't give an identity the unrestricted data access required by the authorized engine model. For delegated calls, the API accepts `OneLake.Read.All` or `OneLake.ReadWrite.All`. For supported identities and permissions, see the [API reference](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records).

## Architecture

The authorization flow separates OneLake data access from Fabric REST access-metadata requests:

1. The end user submits a query to the third-party engine.
1. The engine uses its service principal or managed identity to authenticate to OneLake and request the required data through OneLake APIs.
1. OneLake returns the requested raw data to the engine, not to the end user.
1. The engine uses the same identity with a Fabric API token to call Get Principal Access Records, passing the end user's Microsoft Entra object ID.
1. The engine retrieves all pages of the user's effective access records from Fabric REST and enforces the returned table access decisions, RLS constraints, and CLS constraints on the data in its own compute layer.
1. The engine returns only permitted results to the end user.

The engine can plan data reads and access-metadata requests together, but it must authorize access before returning any data.

## Step 1: Set up the engine identity

Your engine needs a Microsoft Entra identity to read data files and access metadata.

1. Create or identify a service principal or managed identity in Microsoft Entra ID. For more information, see [Application and service principal objects in Microsoft Entra ID](/entra/identity-platform/app-objects-and-service-principals).
1. Add the identity to the workspace **Member** role. For more information, see [Roles in workspaces](../../fundamentals/roles-workspaces.md).
1. Ensure the identity has unrestricted read access to each table it queries. Don't apply RLS or CLS constraints to the engine identity.

You can revoke the engine's workspace access by removing it from the workspace role. Ensure your engine revalidates access rather than continuing to serve results from a stale cache.

## Step 2: Read data from OneLake

Use the standard Azure Data Lake Storage (ADLS) Gen2 compatible APIs to read data files. Access OneLake data at:

```text
https://onelake.dfs.fabric.microsoft.com/{workspaceId}/{itemId}/Tables/{schema}/{tableName}/
```

For data reads, request a token with the scope `https://storage.azure.com/.default`. This token is separate from the Fabric API token used in the next step.

Read Delta tables with a Delta-aware reader that respects the transaction log. Don't build query results by reading every Parquet file in a table directory.

For more information on OneLake APIs, see [OneLake access with APIs](../onelake-access-api.md).

## Step 3: Fetch the user's effective access

Call [Get Principal Access Records](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records) with a Fabric API token. Specify `principalId` explicitly so that the API evaluates the end user rather than the engine identity.

For a table-oriented integration, request expanded tables:

```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{itemId}/principalDataAccessRecords?principalId={principalId}&rootPath=Tables&expandTables=true
Authorization: Bearer <fabric-api-token>
```

This GET request has no body. `expandTables=true` is valid only when `rootPath` scopes the request to tables.

### Sample: Fetch all access records (Python)

The following example uses `azure-identity` and `requests` to authenticate as the engine's service principal and retrieve every page before making the records available for authorization. Supply credentials securely rather than embedding secrets in source code.

```python
import requests
from azure.identity import ClientSecretCredential

tenant_id = "<your-tenant-id>"
client_id = "<your-service-principal-client-id>"
client_secret = "<your-service-principal-secret>"

credential = ClientSecretCredential(tenant_id, client_id, client_secret)

workspace_id = "<workspace-id>"
item_id = "<item-id>"
user_object_id = "<end-user-entra-object-id>"

token = credential.get_token("https://api.fabric.microsoft.com/.default").token
url = (
    f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/"
    f"items/{item_id}/principalDataAccessRecords"
)
headers = {"Authorization": f"Bearer {token}"}
params = {
    "principalId": user_object_id,
    "rootPath": "Tables",
    "expandTables": "true",
    "pageSize": 500
}

all_entries = []
while True:
    response = requests.get(url, headers=headers, params=params, timeout=30)
    response.raise_for_status()
    if response.status_code != 200:
        raise RuntimeError(
            f"Expected access records, received HTTP {response.status_code}"
        )

    page = response.json()
    all_entries.extend(page["value"])
    continuation_token = page.get("continuationToken")
    if not continuation_token:
        break
    params["continuationToken"] = continuation_token
```

This example retrieves metadata only; it doesn't authorize a query or apply filters. If any page fails, fail the query rather than using a partial result. For long-running requests, refresh expired tokens and follow the [Fabric REST API pagination guidance](/rest/api/fabric/articles/pagination).

### Sample expanded-table response

The response includes an `ETag` header for the computed access state:

```http
ETag: "ccaa9212-0f33-4a42-ae8c-9de28f112222"
```

```json
{
  "value": [
    {
      "type": "ExpandedTable",
      "path": "/Tables/dbo/Customers",
      "access": ["Read"],
      "effect": "Permit",
      "columnConstraints": [
        {
          "name": "CustomerKey",
          "columnEffect": "Permit",
          "columnAction": ["Read"]
        }
      ],
      "rowsConstraint": "SELECT * FROM [dbo].[Customers] WHERE [CustomerKey] > 10"
    },
    {
      "type": "ExpandedTable",
      "path": "/Tables/dbo/Employees",
      "access": ["Read"],
      "effect": "Deny"
    }
  ]
}
```

The user can read only the permitted rows and columns of `Customers`. The `Employees` entry is a denial, not a grant. For nonexpanded table entries and folder entries, see the [response definitions](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records#definitions).

## Step 4: Apply security filters

Your engine must enforce access decisions and constraints before returning data. The following guidance applies to the expanded-table response used in this walkthrough.

### Table access

Retrieve every page before deciding access. Match the requested table to its returned path, including the leading `/`. Require a supported entry type, a `Permit` effect, and `Read` access. Don't grant access merely because a path appears in the response.

If the table has no permitted read access, deny the query. Honor `Deny` entries. If your engine encounters an entry type, effect, or combination of records it can't safely interpret, fail the query rather than ignoring it or returning unfiltered data.

### Row-level security

When an expanded-table entry has a `rowsConstraint`, parse and enforce the complete T-SQL expression. Effective constraints can combine multiple `SELECT` statements with `UNION`; don't extract a `WHERE` clause through string splitting or assume that a single predicate represents the full policy.

For example:

```sql
SELECT * FROM [dbo].[Customers] WHERE [customerId] = '123' UNION SELECT * FROM [dbo].[Customers] WHERE [customerID] = 'ALFKI'
```

Use a parser and execution strategy that preserve the expression's semantics in your engine. For the syntax used to define OneLake RLS rules, see [Row-level security syntax reference](./row-level-security-syntax.md).

If no row constraint applies to a permitted table, no row filtering is needed. If a constraint is present but can't be interpreted or enforced, fail the query and return no data.

### Column-level security

For expanded-table entries, `columnConstraints` describes the permitted columns. Enforce each column's `columnEffect` and `columnAction`; don't treat a column name alone as an access grant. Column names are case-sensitive, and `*` represents all columns.

If no column constraint applies to a permitted table, no column filtering is needed. When constraints apply, expose only permitted columns. Don't treat an empty or unsupported constraint as unrestricted access.

Apply RLS while the engine still has the columns needed to evaluate its expressions, then restrict the columns exposed to the user. A column needed internally to evaluate RLS must not become visible merely because the filter uses it.

> [!IMPORTANT]
> If access retrieval, policy interpretation, or enforcement fails, fail the query without returning data. Don't fall back to unfiltered data, including from cached results.

## Step 5: Validate caches and detect changes

Use the response header `ETag` as an opaque validator for the computed access state. The new response doesn't expose the legacy `identityETag` and `metadataETag` fields. Don't use the new `ETag` as a substitute for either field individually.

Scope cached access records to the workspace, item, target principal, root path, and table-expansion options. Keep the complete paginated result together rather than treating an individual page as the user's full access.

The API accepts quoted `ETag` values in `If-Match` and `If-None-Match` headers. For supported conditional-request behavior, see the [API reference](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records#request-header). Revalidate access before serving cached data, and refresh the complete access result when the computed state changes. Don't treat an API failure as confirmation that a cached policy is still valid.

Security changes aren't necessarily visible immediately:

- OneLake security role changes take approximately 5 minutes to propagate.
- Microsoft Entra group membership changes take approximately 1 hour to appear in OneLake.
- Fabric engines can have additional caching layers.

Account for propagation latency when validating changes. An unchanged `ETag` doesn't remove that latency.

## Error handling

Handle failed requests before processing data or updating a policy cache. The Python example raises errors; a production integration should also report failures through its logging and monitoring.

| Error or response | Recommended action |
| --- | --- |
| `ItemNotFound` | Verify the workspace and item IDs and the engine identity's access. |
| `InsufficientPermissions` | Verify the caller's workspace role and the target `principalId`. A viewer or contributor can query only their own access. |
| `FolderPathNotFound` or `InputPathInvalid` | Check `rootPath`. Only `Tables` and `Files` are accepted; wildcards aren't supported. |
| `PreconditionFailed` | Refresh access metadata rather than using a stale ETag or stale cached access records. |
| HTTP 429 | Wait for the number of seconds in `Retry-After` before retrying. Don't return unfiltered data while waiting. |
| Other request, parsing, or enforcement failures | Fail the query and report the error. Don't authorize access from incomplete or invalid records. |

For the error contract, see [Get Principal Access Records](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records#responses).

## Security best practices

Follow these practices for an authorized engine:

- **Protect the engine identity credentials.** Store credentials securely, for example in Azure Key Vault.
- **Keep token audiences separate.** Use a storage token for OneLake data reads and a Fabric API token for access-record requests.
- **Always specify the target principal.** Omitting `principalId` evaluates the engine's access, not the end user's access.
- **Enforce every applicable constraint.** Handle deny decisions, RLS, and CLS before returning results.
- **Deny access by default.** Missing permissions, unsupported policies, and failed requests must not expose data.
- **Revalidate cached access.** Don't serve stale results after access changes or failed validation.
- **Audit access.** Log the target user, requested tables, and authorization outcome for troubleshooting and compliance.

## Limitations

Get Principal Access Records is in preview. The engine identity still needs unrestricted data access, and your engine must implement policy enforcement. The API returns access metadata; it doesn't filter raw files or query results for you.

This walkthrough uses expanded-table entries. If you request nonexpanded table entries or folder entries, implement their distinct response structures rather than reusing the expanded-table logic.

## Related content

- [Get Principal Access Records API reference](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records)
- [Deprecated Get authorized access for a principal API reference](./authorized-access-for-principal-reference.md)
- [OneLake security integrations overview](./onelake-security-integrations-overview.md)
- [OneLake security integrations reference](./onelake-security-integrations-reference.md)
- [How OneLake security controls data access](./data-access-control-model.md)
- [Table, column, and row-level security in OneLake](./table-column-row-security.md)
