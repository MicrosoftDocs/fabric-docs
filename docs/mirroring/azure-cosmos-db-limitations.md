---
title: "Limits and Quotas in Microsoft Fabric Mirrored Databases From Azure Cosmos DB"
description: This article includes a list of limitations and quotas for Microsoft Fabric mirrored databases from Azure Cosmos DB.
ms.reviewer: mjbrown
ms.date: 12/08/2026
ms.topic: limits-and-quotas
ai-usage: ai-assisted
ms.custom:
  - references_regions
---

# Limitations in Microsoft Fabric mirrored databases from Azure Cosmos DB

This article details the current limitations for Azure Cosmos DB accounts mirrored into Microsoft Fabric. The limitation and quota details on this page are subject to change in the future.

## Availability limitations

- [!INCLUDE [fabric-mirroreddb-supported-regions](./includes/fabric-mirroreddb-supported-regions.md)]

- Mirroring is only available for these Azure Cosmos DB account types listed here.

  | Azure Cosmos DB account type | Available |
  |---|---|
  | **API for NoSQL** | Yes |
  | **API for MongoDB (RU-based)** | No |
  | **API for Apache Gremlin** | No |
  | **API for Table** | No |
  | **API for Apache Cassandra (RU-based)** | No |
  | **Managed Instance for Apache Cassandra** | No |
  | **DocumentDB (vCore-based)** | No |
  | **Sovereign Cloud (Azure Government and Azure China)** | No |

## Account and database limitations

- You can enable mirroring only if the Azure Cosmos DB account is configured with either 7-day or 30-day continuous backup.

- All current limitations of the continuous backup feature in Azure Cosmos DB also apply to Fabric mirroring.

  - These limitations include, but aren't limited to the inability to disable continuous backup once enabled and lack of support for multi-region write accounts. For more information, see [Azure Cosmos DB continuous backup limitations](/azure/cosmos-db/continuous-backup-restore-introduction#current-limitations).

  - You can enable both the analytical store and continuous backup features on the same Azure Cosmos DB account.

- You can't disable the analytical store feature on Azure Cosmos DB accounts with continuous backup enabled.

- You can't enable continuous backup on an Azure Cosmos DB account that previously disabled the analytical store feature for a container.

## Security limitations

- Mirroring doesn't support customer managed keys (CMK) on OneLake.

- Mirroring isn't supported for Azure Cosmos DB accounts that have data mapping enabled.

- Azure Cosmos DB read-write account keys and Microsoft Entra ID authentication with role-based access control are the only supported mechanisms to connect to the source account. Read-only account keys and managed identities aren't supported.

  - For Microsoft Entra ID authentication, the following role-based access control permissions are required:

    - `Microsoft.DocumentDB/databaseAccounts/readMetadata`

    - `Microsoft.DocumentDB/databaseAccounts/readAnalytics`  

  > [!NOTE]
  > For more information, see [data plane role-based access control documentation](/azure/cosmos-db/nosql/how-to-grant-data-plane-access).
  >
  > For an example of a script to auto-apply a custom role-based access control role, see [`rbac-cosmos-mirror.sh` on azure-samples/azure-cli-samples](https://github.com/Azure-Samples/azure-cli-samples/blob/master/cosmosdb/common/rbac-cosmos-mirror.sh).

- You must update the connection credentials for Fabric mirroring if the account keys are rotated. If you don't update the keys, mirroring fails. To resolve this failure, stop replication, update the credentials with the newly rotated keys, and then restart replication.

- Fabric users with access to the workspace automatically inherit access to the mirror database. However, you can granularly control workspace and tenant level access to manage access for users in your organization.

- You can directly share the mirrored database in Fabric.

- Azure Cosmos DB accounts with virtual networks or private endpoints are supported. You can set up access either by allowing Fabric through the account firewall or by using a virtual network data gateway connection. Both approaches use a trusted-workspace network ACL bypass and OAuth authentication. The virtual network data gateway setup also uses REST-based mirrored database creation. In that setup, the Azure Cosmos DB connector runs in the Fabric Replicator service, not on the gateway. Ongoing mirroring data travels over an internal Microsoft network and doesn't traverse the public internet. This traffic doesn't traverse your virtual network data gateway or your private endpoint. For more information, see [Configure mirroring for Azure Cosmos DB accounts with network restrictions](azure-cosmos-db-private-network.md).

- Data in OneLake doesn't support private endpoints, customer managed keys, or double encryption.

## Permissions limitations

- If you only have viewer permissions in Fabric, you can't preview or query data in the SQL analytics endpoint.

- If you intend to use the data explorer, the Azure Cosmos DB data explorer doesn't use the same permissions as Fabric. Requests to view and query data using the data explorer are routed to Azure instead of Fabric.

## Data explorer limitations

- Fabric Data Explorer queries are read-only. You can view existing containers, view items, and query items.

- You can't create or delete containers using the data explorer in Fabric.

- You can't insert, modify, or delete items using the data explorer in Fabric.

- You can avoid sharing the source database by only sharing the SQL analytics endpoint with other users for analytics.

- You can't turn off the data explorer in a mirrored database.

## Replication limitations

- Fabric OneLake mirrors from the Azure write region (hub). If you fail over the account to a recovery region, mirroring continues to use the current write region.

- Delete operations in the source container are immediately reflected in Fabric OneLake using mirroring. Soft-delete operations using time-to-live (TTL) values isn't supported.

- Mirroring doesn't support custom partitioning.

- Fabric has existing limitations with T-SQL. For more information, see [T-SQL limitations](../data-warehouse/tsql-surface-area.md#limitations).

[!INCLUDE[Cosmos DB Mirroring Limitations](cosmos-db/includes/mirroring-limitations.md)]

<a id="data-warehouse-limitations"></a>

## SQL analytics endpoint limitations

- Tables created before November 18, 2025, use **varchar(8000)**. They upgrade to **varchar(max)** automatically at the next schema change. To upgrade sooner, stop and restart replication, which reseeds all tables.

- The SQL analytics endpoint supports **varchar(max)** up to 2 MB for tables created after November 18, 2025.

## Mirrored item limitations

- To enable mirroring for an Azure Cosmos DB account in a workspace, you need either the **admin** or **member** role in your workspace.

- Stopping replication disables mirroring completely.

- Starting replication again reseeds all of the target warehouse tables. This operation effectively starts mirroring from scratch.

## Related content

- [Mirroring Azure Cosmos DB](../mirroring/azure-cosmos-db.md)
- [FAQ: Microsoft Fabric mirrored databases from Azure Cosmos DB](../mirroring/azure-cosmos-db-faq.yml)
- [Troubleshooting: Microsoft Fabric mirrored databases from Azure Cosmos DB](../mirroring/azure-cosmos-db-troubleshooting.yml)

