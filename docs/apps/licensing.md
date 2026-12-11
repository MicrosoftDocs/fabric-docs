---
title: Choose a licensing option for Fabric Apps
description: Determine which licensing option you need to create or consume Fabric apps based on your existing licenses, app requirements, and billing model.
ms.topic: concept-article
ms.reviewer: mksuni
ms.date: 12/10/2026
ai-usage: ai-assisted
---

# Choose a licensing option for Fabric Apps

The license or billing option you use determines whether you can create a Fabric app, which capabilities are available, and how app usage is funded. A Fabric (Free) license alone doesn't let you create Fabric apps.

Use this article to identify an option that meets your requirements. For charges associated with apps deployed to Fabric capacity, see [Pricing and capacity usage for Fabric Apps](pricing.md).

## Compare available options

| Option | Entry point | Can you create an app? |
| --- | --- | --- |
| Fabric (Free) | Power BI or Fabric portal | No; access and consumption only |
| Power BI Pro | Power BI portal or [Power BI Desktop for Apps](create-app-power-bi-desktop.md) | Yes, within Power BI Pro limits |
| Fabric capacity or Fabric Free Trial | Fabric portal or [Power BI Desktop for Apps](create-app-power-bi-desktop.md) | Yes |

## Fabric (Free)

With a Fabric (Free) license, you can share and use Fabric app items in a workspace with supported Fabric-enabled capacity when you have the required permissions. Power BI dependencies have separate licensing requirements when users access them through delegated authentication. See [Share an app and access its dependencies](#share-an-app-and-access-its-dependencies).

This license alone doesn't provide the entitlement to create Fabric apps. To create an app, you need one of the other options in the comparison table. Using a Fabric (Free) license with a workspace assigned to trial or paid Fabric capacity is a separate option from using the free license alone.

## Power BI Pro

A Power BI Pro license lets you create and publish Fabric apps from the Power BI portal on Microsoft-managed capacity, subject to the limits in this section.

To create an app with Pro, sign in to the Power BI portal and use a Pro workspace. You don't need to assign Fabric capacity. Follow [Create an app from the portal](create-app.md#create-an-app-from-portal) for the workspace selection and app creation steps.

Consumers can use a Fabric (Free) or Power BI Pro license to access the Fabric app item in a Pro workspace. They don't need Pro solely because the app was created with Pro. For permissions and dependency licensing requirements, see [Share an app and access its dependencies](#share-an-app-and-access-its-dependencies).

> [!NOTE]
> If your Microsoft 365 E5 subscription includes Power BI Pro, you can use that entitlement for Fabric Apps.
> Power BI Pro is included in eligible E5 plans, so you don't need a separate Pro license for the same user.
> The app limits stay the same as for standalone Power BI Pro.

### Power BI Pro limits

These limits apply to both standalone Power BI Pro and Power BI Pro included in an eligible Microsoft 365 E5 subscription.

| Capability | Limit or support |
| --- | --- |
| App database | PostgreSQL, with a maximum database size of 1 GB |
| Rayfin functions | Not supported |
| File storage | Not supported |
| Anonymous data access | Not supported; authenticated callers required |
| Public sites | Not supported; authentication required for static sites |
| Connectors | Supported for semantic models and data connectors to a lakehouse, warehouse, and SQL database in Fabric |

## Fabric capacity and trial

With a Fabric license and a workspace assigned to trial or paid Fabric capacity, you can create, publish, share, and manage Fabric apps in the Fabric portal. For paid capacity, app operations consume capacity units from the capacity assigned to your workspace.

You can share a capacity-backed Fabric app with another user who has a Fabric license, including Fabric (Free), in the same tenant and the required item permissions. Check any Power BI dependency licensing separately when the app accesses that dependency on behalf of the user.

Use the trial for evaluation within its duration and feature restrictions. If you need to continue using capacity-backed apps after the trial, assign the workspace to paid Fabric capacity. Review [capacity usage and billing](pricing.md) when planning this option.

For trial and capacity details, see [Try Microsoft Fabric for free](../fundamentals/fabric-trial.md).

## Share an app and access its dependencies

Consumers need a Fabric (Free) or Power BI Pro license for either deployment option. They don't need their own capacity.

| App deployment option | Consumer license | Capacity requirement |
| --- | --- | --- |
| Power BI Pro workspace | Fabric (Free) or Power BI Pro. | Microsoft-managed; no Fabric capacity assignment required. |
| Fabric capacity workspace | Fabric (Free) or Power BI Pro. | Uses the workspace's assigned F, trial, or Fabric-enabled Premium P capacity. |

- Consumers must be in the same tenant and have app permissions. You need sharing authority to grant access; a license alone doesn't grant permissions.
- The F64 minimum for Free users viewing Power BI content doesn't apply to the Fabric app item. Dependencies have separate licensing requirements, as described below.

For general licensing rules, see [Microsoft Fabric licenses and capacity](../enterprise/licenses.md#per-user-or-individual-licenses).

### Check dependency licensing separately

Requirements differ for semantic models and data connectors.

#### Semantic models

If your app uses a semantic model, check the workspace combination:

| App workspace | Semantic model workspace | Semantic model access |
| --- | --- | --- |
| Pro | Pro | Supported |
| Pro | Fabric capacity | Supported |
| Fabric capacity | Pro | Blocked |
| Fabric capacity | Fabric capacity | Supported |

Supported combinations still require the appropriate semantic model permissions and Power BI license. Sharing the app doesn't replace these requirements. See [Share a Fabric app](share-app.md).

#### Data connectors

Data connectors to a SQL database in Fabric, a lakehouse's SQL analytics endpoint, or a warehouse on Fabric capacity are supported even when the app is in a Pro workspace.

The app builder needs access to configure the data sources. At runtime, application-authenticated connections require the app identity's source permissions; delegated connections require each caller's source permissions. See [Choose the source identity](connectors.md#choose-the-source-identity).

## Related content

- [Pricing and capacity usage for Fabric Apps](pricing.md)
- [Try Microsoft Fabric for free](../fundamentals/fabric-trial.md)
- [Create your first Fabric Apps project](create-app.md)
- [Deploy a Fabric Apps project to Fabric](deploy-app.md)
