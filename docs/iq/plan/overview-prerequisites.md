---
title: Prerequisites for Planning
description: This article lists the prerequisites for using planning in Fabric.
ms.topic: overview
ms.date: 09/23/2026
ai-usage: ai-assisted
#customer intent: As a user, I want to know the prerequisites for using planning.
---

# Prerequisites for planning in Fabric

This article lists all the required prerequisites, tenant settings, and capacity settings that must be configured to use planning in Fabric.

## Tenant settings

[Fabric administrators](../../admin/roles.md) can grant access to these settings in **OneLake catalog** > **Govern** > **Configurations** > [**Tenant settings**](../../admin/tenant-settings-index.md).

> [!NOTE]
> **Native planning engine - OneLake storage for plan metadata (in preview)**
>
> Experience greater performance and newer capabilities in Fabric plan by enabling the native planning engine. Plan supports OneLake as the storage location for application metadata and for planning sheet writeback data. Enable this capability that is currently in preview. To learn more on enabling this setting, see [OneLake enablement setting](./onelake-enablement-tenant-setting.md#enable-onelake-storage-for-new-plan-items).
>
> After you enable this tenant setting in the admin portal and on the corresponding workspace, plan item metadata for new plan items is automatically stored in OneLake. You won't need to configure a [connection to a SQL database in Fabric](#viewer-collaboration-soon-to-be-deprecated) to support multiuser collaboration.

* Under [Integration settings](../../admin/tenant-settings-index.md#integration-settings), enable **Allow XMLA endpoints and Analyze in Excel with on-premises semantic models**.

   :::image type="content" source="media/overview-prerequisites/allow-xmla-endpoints.png" alt-text="Screenshot of enabling allow xmla endpoints and analyze in excel with on-premises semantic models.":::

* Under [Developer settings](../../admin/tenant-settings-index.md#developer-settings), enable **Embed content in apps**.

   :::image type="content" source="media/overview-prerequisites/embed-content-apps.png" alt-text="Screenshot of Developer settings with the Embed content in apps toggle enabled and applied to the entire organization.":::

* For service principal-based authentication, enable [Service principals can call Fabric public APIs](../../admin/service-admin-portal-developer.md#service-principals-can-call-fabric-public-apis) under **Developer settings**.

   :::image type="content" source="media/overview-prerequisites/service-principal-calls.png" alt-text="Screenshot of enabling service principals can call Fabric public APIs option." lightbox="media/overview-prerequisites/service-principal-calls.png":::

## Capacity settings

* Semantic models used in planning must be hosted on supported capacities, such as

   * **Power BI Premium capacities (P1, P2, and higher)**
   * **Microsoft Fabric capacities (F SKUs)**

* Planning scenarios that rely on XMLA endpoints require supported **Microsoft Fabric capacities (F SKUs)** or **Power BI Premium capacities (P1–P5)**. Power BI Pro and Power BI Premium Per User (PPU) aren't supported for these scenarios. Some lower-capacity SKUs can also have XMLA and memory limitations that prevent supported usage.

* In **OneLake catalog** > **Govern** > **Capacities**, ensure that the **XMLA Endpoint** setting is configured as **Read Only** or **Read Write**.

    :::image type="content" source="media/overview-prerequisites/set-xmla-read-only.png" alt-text="Screenshot of setting xmla endpoints as read only or read write.":::

## Database connections

Configure the following database connections to enable specific scenarios such as viewer collaboration and writeback.

### Viewer collaboration (soon to be deprecated)

For plan items created with the previous planning engine, a SQL database in Fabric (`__fabric_plan_sys`) is automatically created in your workspace to store plan report metadata. For items that haven't been migrated to OneLake, create and share a connection to this database with report viewers so they can collaborate on the plan report. For more information, see [Create a database connection for collaboration](planning-how-to-create-database-connection.md).

> [!NOTE]
> This database connection for collaboration isn't required for new plan items created after you enable OneLake storage in tenant and workspace settings, or for existing items after you migrate them to OneLake. During preview, existing items that haven't been migrated still require the connection for collaboration. At general availability (GA), this connection will be deprecated and all plan item metadata will be automatically stored in OneLake. To learn more, see [OneLake enablement](./onelake-enablement-tenant-setting.md).

### Writeback destination

Create and configure a Fabric SQL database connection for the following purposes:

* As the writeback destination for planning sheets if you want to write back plan data to a SQL database in Fabric. For more information, see [Create a writeback destination](planning-writeback/planning-how-to-persist-data.md#create-a-writeback-destination). To choose OneLake instead, enable the [native planning engine](#tenant-settings) in both tenant and workspace settings. For existing plan items, also [migrate the item to OneLake](./onelake-enablement-tenant-setting.md#migrate-existing-plan-items-to-onelake).

* To create PowerTable table apps and manage your master and transactional data in Fabric SQL databases.
