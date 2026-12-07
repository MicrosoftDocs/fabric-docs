---
title: What is the Chargeback app?
description: Learn how the Microsoft Fabric Chargeback app shows capacity admins which teams and workloads drive usage, so you can allocate costs based on actual consumption.
author: dknappettmsft
ms.author: daknappe
ms.reviewer: kishanpujara
ms.topic: concept-article
ms.date: 12/03/2026
ai-usage: ai-assisted
#customer intent: As a capacity admin, I want to understand what the Microsoft Fabric Chargeback app does so that I can allocate capacity costs based on actual consumption.
---

# Microsoft Fabric Chargeback app

The Microsoft Fabric Chargeback app is a reporting app that helps you understand which teams, users, and workloads drive capacity usage. Use it to build chargeback processes that allocate costs based on actual consumption instead of flat estimates.

As a capacity admin, you can break down usage across workspaces, items, domains, users, and workspace tags, and share the report with stakeholders to support transparent, informed cost management.

## Install the Fabric Chargeback app

To install the app, follow the instructions in [Install the Microsoft Fabric Chargeback app](chargeback-app-install.md).

## Visuals

> [!NOTE]
> If a workspace or item isn't associated with any domain or subdomain, its usage is categorized under **No domain** or **No subdomain**.

The report includes the following visuals:

- **Workspace, item, domain/subdomain, user, and workspace-tag utilization** – Select the corresponding tab to view utilization by that category. Workspace, item, domain/subdomain, and user views show utilization percentages. The Tags view shows individual workspace tags ranked by utilization in CU seconds.
- **Utilization (CU) by date** – Shows your daily utilization.
- **Utilization (CU) details** – Shows utilization and user details in a matrix. Select **Total**, **Week**, or **Day** to change the view, or select **Analyze** to explore consumption using a decomposition tree. Point to the users column in the matrix to see the breakdown of Utilization (CU) by user.

### Workspace tags

Workspace-tag filtering is available on the **Chargeback**, **Workspace Details**, and **Export Data** pages. Selecting multiple tags includes usage associated with any of the selected tags.

On the **Chargeback** page, use the **Tags** tab to compare consumption by individual workspace tag. On the **Workspace Details** page, switch between **Items** and **Tags** to compare item or individual-tag consumption for the selected workspace.

> [!NOTE]
> Workspace-tag associations reflect the tags recorded with usage during the selected period, not necessarily the workspace's current tags. Usage without workspace tags is categorized under **No workspace tag**.

## Drill through

To see more details, select and hold (or right-click) a workspace, item, domain/subdomain, or user in a supported visual and drill through to one of the following pages:

- **Workspace details** – Shows the utilization of a specific workspace. Switch between **Items** and **Tags** to view the top consumers. The **Untagged utilization (CU)** card shows CU seconds consumed by usage without workspace tags.
- **Item details** – Shows the utilization of a specific item.
- **Domain details** – Shows the utilization of a specific domain or subdomain.
- **User details** – Shows an individual user's utilization over time, with breakdowns by workspace, item, and operation. The detailed utilization hierarchy includes capacity, workspace, item, item kind, operation, and billing type.

On the Chargeback and detail pages, select Total, Week, or Day to change the detailed utilization view, or select Analyze to explore consumption using the available fields.

> [!NOTE]
> Top N views can show more than the selected number of entries when values are tied.

## Data export

To export the report's data, select **Export data**. This action takes you to a page with a matrix visual that shows utilization and user details for all available capacities. Use the slicers to filter the data and the **Week** or **Day** buttons to change the view. Point to the matrix, select **More options**, and then export the data.

To export data for specific fields, including workspace tag combinations, select those fields from the **Select fields to add in hierarchy** slicer. Apply the selection if prompted.

> [!NOTE]
> You might encounter this error during export: “This visual has exceeded the available resources. Try filtering to decrease the amount of data displayed.”
>
> To resolve this error, either apply filters to reduce the data volume or avoid expanding multiple capacities to a lower granularity level, such as item name, during export.

## Considerations and limitations

When you use the Microsoft Fabric Chargeback app, be aware of the following considerations and limitations:

- The Fabric Chargeback report data isn't real-time. It refreshes daily. To trigger a refresh manually, go to the workspace where the app is installed.
- After you apply a tag to a workspace, allow 2–3 hours for workspace-tag data to become available. The tag appears in the report after a subsequent scheduled or manual data refresh.
- Individual workspace-tag CU values aren't additive when usage has multiple tags.
- If an operation isn't associated with a user, or if a service principal initiates the operation, the report shows the username as "Power BI Service".
- When the [Show user data in the Fabric Capacity Metrics app and reports](../admin/service-admin-portal-audit-usage.md#show-user-data-in-the-microsoft-fabric-capacity-metrics-app-and-reports) setting is disabled, the report shows the username as "Masked user" for nonservice operations, and the user count considers all masked users as a single user.
- Visuals on the **Export Data** page might fail to render properly when you apply too many drill-downs because of memory limitations in Power BI. To avoid this problem, either apply filters to reduce the data volume or avoid expanding multiple capacities to a lower granularity level, such as item name, during export.
- The semantic model that the Microsoft Fabric Chargeback app uses is supported only for use by the reports provided in the app. Consumption from, usage of, or modification of the semantic model isn't supported.

## Related content

- [Install the Microsoft Fabric Chargeback app](chargeback-app-install.md)
- [Tags in Microsoft Fabric](../governance/tags-overview.md)
- [Apply tags to a workspace](../governance/tags-apply.md#apply-tags-to-a-workspace)
- [Chargeback Azure Reservation costs](/azure/cost-management-billing/reservations/charge-back-usage)
- [View amortized benefit costs](/azure/cost-management-billing/reservations/view-amortized-costs)