---
title: IQ Sharing overview
description: Learn how IQ Sharing lets organizations share supported Fabric items across tenants, including data items and ontologies.
ms.reviewer: shivnarayanan
ms.topic: overview
ms.custom: references_regions
ms.date: 12/02/2026
ai-usage: ai-assisted
#customer intent: As a Fabric user, I want to understand IQ Sharing so that I can choose the right cross-tenant item-sharing option.
---

# IQ Sharing overview (preview)

IQ Sharing lets you share supported Fabric items across tenants, including lakehouses, warehouses, mirrored items, and ontologies. As a producer, you create a **Share** to select what to share and who can receive it. When a recipient accepts your invitation, Fabric creates a **Share Subscription** in their workspace to manage their access to the shared items. **Share** and **Share Subscription** are the item names you see in Fabric.

Shared items give consumers access to data and context. You can share context through ontologies or Markdown (`.md`) files stored in a lakehouse. Consumers don't need an identity in the producer's tenant. Underlying data remains in the producer's tenant, while shared ontology metadata is copied to the consumer's tenant.

> [!NOTE]
> IQ Sharing is currently in preview. This preview is provided without a service-level agreement and isn't recommended for production workloads. Certain features might not be supported or might have constrained capabilities. For more information, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Terminology

| Term | Definition |
| --- | --- |
| Producer | The organization or user that owns the source items, creates and manages the Share, and controls access to the shared items. |
| Consumer | The person or organization that accepts a Share into a workspace in their Fabric tenant. |
| Share | The producer-side Fabric item that identifies the shared items, recipients, expiration configuration, and invitation. The producer creates and manages this item. |
| Share Subscription | The consumer-side Fabric item created when a consumer accepts a Share. It provides information about the Share and links to the shared items. The consumer manages this item in the destination workspace. |
| Mirrored OneLake | The consumer-side item through which the consumer accesses a shared data item's data. When a Share is accepted, Fabric represents each shared data item in the consumer's workspace through a Mirrored OneLake item. A Mirrored OneLake item can be created only through IQ Sharing. |
| Invitation | The URL that lets an intended recipient review and accept a Share. The URL alone doesn't replace recipient authorization. |

## How IQ Sharing works

IQ Sharing uses a common invitation and acceptance workflow for supported data items and ontologies. In this article, *data items* are Fabric items that provide access to data, including lakehouses, warehouses, and mirrored items. For the full list, see [Supported item types](#supported-item-types). How consumers access shared content depends on the item type.

### Create a Share and accept the invitation

The producer creates a Share, selects supported Fabric items, adds recipients, and sets the required expiration date. IQ Sharing generates an invitation URL that the producer sends to the intended consumers.

Each invited recipient uses the URL to review the Share and selects a destination workspace in their tenant. Fabric creates a Share Subscription where the consumer can monitor expiration and view the shared items.

:::image type="content" source="media/onelake-share-overview/share-invitation.png" alt-text="Diagram showing an invitation connecting a Share in the producer tenant to a Share Subscription and Mirrored OneLake items in the consumer tenant." lightbox="media/onelake-share-overview/share-invitation.png":::

### Share data items

For shared data source items like lakehouses and warehouses, Fabric creates read-only Mirrored OneLake items that provide access to the producer's data through shortcuts. The underlying data stays in the producer's tenant and isn't copied.

For a shared lakehouse, Markdown files can provide business definitions, descriptions, and usage guidance alongside the data. These files don't automatically configure downstream analytics or data agents.

:::image type="content" source="media/onelake-share-overview/in-place-data-access.png" alt-text="Diagram showing Fabric-managed shortcuts between producer and consumer tenants, with no data movement or guest account in the producer tenant." lightbox="media/onelake-share-overview/in-place-data-access.png":::

Changes to tables within an already shared data item, including added or deleted tables, automatically appear for consumers. You don't need a separate export pipeline to propagate these source changes.

:::image type="content" source="media/onelake-share-overview/shared-table-updates.png" alt-text="Diagram showing source table updates and deletions reflected in the consumer's Mirrored OneLake items." lightbox="media/onelake-share-overview/shared-table-updates.png":::

### Share ontologies

When you share an ontology, Fabric copies its metadata to the consumer's tenant to create a consumer ontology. The consumer ontology has data bindings to Mirrored OneLake items for the shared lakehouse data sources. The underlying data stays in the producer's tenant.

Include the ontology and all required lakehouse items in the Share. They must reside in the same producer workspace.

Changes to the producer ontology's definition automatically appear in consumer ontologies. Consumer ontologies are read-only.

Adding a data source to the producer ontology doesn't automatically include it in the Share or grant consumers access. Explicitly add the lakehouse item to the existing Share.

### Refresh added or removed items

When the producer adds or removes items from a Share, consumers refresh their Share Subscriptions to reflect those changes. This includes lakehouse items added to support a shared ontology.

Refreshing a Share Subscription doesn't grant access to dependencies that the producer hasn't included in the Share.

:::image type="content" source="media/onelake-share-overview/shared-item-updates.png" alt-text="Diagram showing a consumer refreshing a Share Subscription to reflect removed source items and a newly added lakehouse." lightbox="media/onelake-share-overview/shared-item-updates.png":::

### Manage recipients and expiration

The producer can add or revoke recipients and set the required Share expiration date. Expiration automatically ends access to the shared items. Revoking a recipient or deleting the Share also removes access.

As a producer, track who has accepted your Share on the **Recipients** tab.

These lifecycle changes can interrupt dependent analytics. Plan ownership, access duration, and downstream dependencies before you onboard consumers.

:::image type="content" source="media/onelake-share-overview/share-access-lifecycle.png" alt-text="Diagram showing Share expiration ending access to all Mirrored OneLake items in the consumer's Share Subscription." lightbox="media/onelake-share-overview/share-access-lifecycle.png":::

## Supported item types

The current preview supports sharing these Fabric item types:

- Lakehouse
- Warehouse
- Mirrored Azure Cosmos DB
- Mirrored Azure Database for MySQL (preview)
- Mirrored Azure Database for PostgreSQL
- Mirrored Azure Monitor
- Mirrored Azure SQL Database
- Mirrored Azure SQL Managed Instance
- Mirrored database
- Mirrored Dataverse
- Mirrored Dremio catalog
- Mirrored Google BigQuery
- Mirrored Google Lakehouse runtime catalog
- Mirrored Oracle
- Mirrored Salesforce
- Mirrored SAP
- Mirrored Sentinel
- Mirrored SharePoint Online List (preview)
- Mirrored Snowflake
- Mirrored SQL Server
- Azure Databricks storage
- Eventhouse
- KQL database
- Ontology (preview)

Only ontologies that use lakehouse data sources are supported.

## Comparing sharing options

Fabric provides several ways to share items or selected data within and across tenants. Choose an option based on the recipient's tenant, identity, and required sharing unit.

| Consideration | IQ Sharing | External data sharing | Cross-tenant delegated OneLake shortcut | Fabric **Share** permission |
| --- | --- | --- | --- | --- |
| Intended scenario | Share supported Fabric items and their data or context with consumers in another tenant. | Share selected tables or files with a consumer in another tenant | Create a shortcut when the consumer has an identity that can access data in the producer's tenant | Give another user permission to an existing Fabric item in the same tenant. This doesn't work across tenants. |
| What can be shared | Supported Fabric items, including lakehouses, warehouses, mirrored items, and ontologies. Shared lakehouses can include Markdown context files. | Data in selected OneLake tables and files | Data in selected OneLake folders or tables | Supported Fabric items through item permissions |
| Identity requirement | The consumer doesn't need an identity in the producer's tenant | The consumer doesn't need an identity in the producer's tenant | Requires an organizational account or service principal in the producer's tenant | Requires an organizational account or service principal in the producer's tenant |
| Sharing unit | An entire supported Fabric item. For an ontology, include its required data source items in the Share. | Selected tables and files | Selected folders or tables | The Fabric item |
| Setup model | The producer creates a Share and shares the invitation URL | The producer selects **External Data Share**, creates an external data share, and shares the invitation URL | The consumer creates a delegated shortcut by using credentials for the producer's tenant | The producer selects **Share** on an item and grants permissions to users |
| Consumer experience | Acceptance creates a Share Subscription and consumer-side items. Shared data sources are represented by Mirrored OneLake items; a shared ontology creates a consumer ontology with bindings to those items. | The consumer accepts the invitation link and selects a lakehouse. This creates a shared table. | The selected data appears as a shortcut in a lakehouse | The user accesses the producer's item directly |

If you already use external data sharing, you can continue to use it. For new implementations that share an entire item, use IQ Sharing if it supports your scenario.

## Cost

There's no additional charge to create or manage Shares through IQ Sharing. There's no separate charge to package, distribute, update, or revoke a Share.

Consumers incur usage charges when they query or process shared data. The consumer's Fabric capacity is charged for this usage, including applicable OneLake data-access usage.

Producers currently don't incur networking charges when consumers access shared data stored in OneLake. Networking charges might apply in the future, based on the source and destination of each storage access. Microsoft will provide at least 90 days' notice before networking billing starts, including information about pricing, timing, and usage monitoring. For more information, see [Microsoft Fabric pricing](https://azure.microsoft.com/pricing/details/microsoft-fabric/) and [Bandwidth pricing](https://azure.microsoft.com/pricing/details/bandwidth/).

## Key considerations

Before you create or accept a Share, review the common requirements and the considerations for the item types you're sharing.

- **Send invitations yourself.** IQ Sharing doesn't send email notifications when you create a Share. Copy the invitation URL and send it to the intended consumers.

### Data item considerations

When you share data items, keep the following considerations in mind:

- **Shared data in other Fabric experiences.** For data agents, semantic models, and notebooks, you can't use Mirrored OneLake items directly. Create a lakehouse, [create OneLake shortcuts](../shortcuts/create-onelake-shortcut.md) to the Mirrored OneLake item's data, and use that lakehouse in those experiences.
- **OneLake security rules aren't honored.** You can share source items that have OneLake security enabled, but their OneLake security rules aren't honored when consumers access the shared data through IQ Sharing.
- **Manage security in the consumer tenant.** Warehouse SQL permissions and lakehouse permissions configured in the producer's tenant don't propagate to the consumer's tenant. The consumer is responsible for configuring and managing security for the shared data in their tenant.
- **Allow time for large table counts.** When you share a lakehouse or warehouse with thousands of tables, the SQL analytics endpoint can take time to register the table metadata. Allow time for this registration before you query the shared tables through the SQL analytics endpoint.

### Ontology considerations

When you share an ontology, keep the following considerations in mind:

- **Supported data sources.** Only ontologies that use lakehouse data sources are supported.
- **Required dependencies.** The producer ontology and all required data source items must reside in the same workspace and be included in the Share. Cross-workspace dependencies aren't supported.
- **New data sources.** Adding a data source to the producer ontology doesn't automatically add it to the Share or grant consumers access. Explicitly add the source item to the existing Share. You don't need to create a new Share.
- **Region compatibility.** The producer and consumer workspace capacities must be in the same region. Cross-region sharing isn't supported. IQ Sharing supports cross-tenant sharing only; same-tenant sharing isn't supported.
- **Metadata and updates.** Ontology metadata is copied to the consumer tenant, while underlying data remains in the producer tenant. Definition updates automatically appear in consumer ontologies.
- **Read-only access.** Consumers can't modify the shared ontology definition. Make definition changes in the producer ontology.
- **Agent integration.** Shared ontologies work only with Ontology Agent and Operational Agent. Ontologies created through IQ Sharing can't currently be used with data agents.

## Region availability

IQ Sharing isn't available in capacities in the following regions. For Fabric region names and workload availability, see [Fabric region availability](../../admin/region-availability.md).

| Region |
| --- |
| Austria East |
| Belgium Central |
| Denmark East |
| US - East US |
| India - India West |
| Korea South |
| Europe - North Europe |
| Qatar Central |
| UAE Central |
| UK South |
| Europe - West Europe |
| US - West US |

## Related content

- [Create a Share with IQ Sharing](create-share.md)
- [Accept an IQ Sharing invitation](accept-share.md)
- [Manage a Share with IQ Sharing](manage-share.md)
- [Manage a Share Subscription in IQ Sharing](manage-share-subscription.md)
