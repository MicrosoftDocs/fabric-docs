---
title: Fabric IQ in Excel agent (preview)
description: Use Fabric IQ in Excel agent to ask questions grounded in Power BI semantic models and create connected PivotTables with natural-language requests.
author: PM-Sara
ms.author: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: concept-article
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Fabric IQ in Excel agent (preview)

Fabric IQ connects Excel agent to your Power BI semantic models so you can bring trusted business data into a workbook. You can ask data questions and use the grounded answers in the workbook, or describe the analysis you want and have Excel agent build a connected PivotTable without specifying field names.

> [!IMPORTANT]
> The Fabric IQ integration in Excel agent is currently available in preview to Microsoft 365 Insiders. For information about the program, see [Microsoft 365 Insider for business](/microsoft-365-apps/insider/).

For general Excel agent capabilities, availability, licensing, and administrative controls, see [Word, Excel, and PowerPoint Agents in Microsoft Copilot](/copilot/manage/wordexcelppt-agents). This article describes the Fabric IQ integration for commercial work or school accounts.

## What you can do

The integration supports two ways to work with semantic model data:

| Capability | What you ask for | What you get |
| --- | --- | --- |
| Ask data questions. | A business question about data in a semantic model you can access. | An answer grounded in the model's data that you can use in the workbook. |
| Build connected PivotTables. | A description of the analysis you want, without having to specify the model's field names. | A PivotTable connected to the Power BI semantic model for further analysis in Excel. |

Grounded data answering is available across Fabric IQ integrations. Creating connected PivotTables through natural-language requests is specific to Excel agent.

The following examples use `@Fabric IQ` to select the plugin explicitly. Replace `[Semantic Model Name]` with the name of your semantic model.

### Ask data questions and use the answers in a workbook

Ask Excel agent a question about your business data, then ask it to use the result in the workbook. Fabric IQ grounds the answer in the semantic model rather than relying only on the data already in the workbook.

For example:

> @Fabric IQ What are my top 5 subscriptions by Sales in [Semantic Model Name]?

You can follow up with questions about the results or use the returned data for further workbook analysis. Check important results against the source before sharing or acting on them.

### Build connected PivotTables without specifying field names

Describe the comparison, grouping, or summary you need. Excel agent uses the semantic model to build a connected PivotTable without requiring you to identify the exact fields first.

For example:

> @Fabric IQ Create a PivotTable from [Semantic Model Name] to break down Sales by region and period.

A connected PivotTable retains a connection to the semantic model, rather than only placing a query answer in worksheet cells. You can continue analyzing the data by using Excel's PivotTable capabilities. For the underlying connection requirements and behavior, see [Connect Excel to Power BI semantic models](/power-bi/collaborate-share/office-integration/service-connect-excel-power-bi-datasets).

## Prerequisites

You must be a Microsoft 365 Insider to use this preview. You also need access to Excel agent, including its required Microsoft 365 Copilot license and enabled AI models. These host requirements are separate from permission and licensed access to Power BI data. See [Excel agent requirements and admin controls](/copilot/manage/wordexcelppt-agents).

For the Fabric IQ integration, check the following requirements. The Fabric or Power BI licensing requirement is the same for both capabilities.

| Requirement | Ask data questions | Build connected PivotTables |
| --- | --- | --- |
| Power BI content access. | At least Read permission on the semantic model. | Build permission on the semantic model, or at least the Contributor role in the workspace that contains it. |
| Fabric or Power BI licensing. | A license that allows you to access the source model in the Power BI service. | A license that allows you to access the source model in the Power BI service. |
| [Fabric data in Microsoft Copilot](#allow-fabric-data-in-microsoft-copilot). | Enabled for your account or group. | Enabled for your account or group. |
| [Excel live-connection tenant setting](#allow-connected-pivottables). | Not required solely to get a grounded data answer. | Enabled for your account or group. |

A paid Microsoft 365 Copilot license doesn't replace a Power BI license or grant access to a semantic model.

Read access alone doesn't grant Build permission. If you can get a grounded answer but can't create a connected PivotTable, check your Build permission, Power BI license, and the Excel live-connection tenant setting.

## Enable the Fabric IQ plugin

After you meet the prerequisites, enable **Fabric IQ** in Excel agent. For steps to select and manage plugins, see [Use plugins and skills to bring more capabilities to Copilot in Excel](https://support.microsoft.com/en-us/excel/copilot/copilot-in-excel-plugins).

> [!NOTE]
> You can also invoke Fabric IQ directly by entering `@Fabric IQ` in your prompt, even if the plugin is turned off for the current session. This doesn't override administrator settings or source permissions.

## Administrative controls

Administrators manage Excel agent access and Fabric data access separately. Making the agent available doesn't grant permission to the underlying semantic models.

### Allow Fabric data in Microsoft Copilot

In the Microsoft 365 admin center, use **Copilot** > **Settings** > **View all** > **Fabric data in Microsoft Copilot** to allow access for all users or specific groups, or to disable access. This setting is enabled by default.

This setting is the shared Fabric data control for Microsoft Copilot experiences, including Copilot Chat and Cowork, not an Excel-only setting. For current configuration steps, see [Manage Fabric data in Microsoft Copilot](/copilot/manage/copilot-powerbi-copilot-chat#manage-fabric-data-in-microsoft-copilot).

### Allow connected PivotTables

For connected PivotTables, a Fabric administrator must also enable **Users can work with semantic models in Excel using a live connection** in the Fabric admin portal. This setting controls Excel live connections; it doesn't grant Build permission or replace content-access licensing requirements.

For configuration, see [Excel live-connection tenant setting](../../admin/service-admin-portal-export-sharing.md#users-can-work-with-semantic-models-in-excel-using-a-live-connection). For additional connection requirements, including on-premises models, see [Connect Excel to Power BI semantic models](/power-bi/collaborate-share/office-integration/service-connect-excel-power-bi-datasets#requirements).

## Licensing and billing

Distinguish the Excel agent experience from the Power BI query workload:

- **Excel agent and AI usage** follow the host's licensing and billing terms.
- **Queries against a semantic model** use the resources that host the model. On Premium or Fabric capacity, interactive query execution consumes that capacity. On shared capacity, queries remain subject to standard Power BI service limits and don't introduce an additional customer capacity charge.

The integration doesn't require a separate Fabric capacity purchase beyond what the source model requires. More data questions and connected analyses can add query workload, just as more report interactions do. For the shared billing model and monitoring guidance, see [Fabric IQ integration licensing and billing](overview.md#licensing-and-billing).

## Security and permissions

Fabric IQ uses the signed-in user's existing access to the semantic model. Row-level security (RLS) and object-level security (OLS) restrict the data returned. The integration doesn't bypass these controls or grant additional source access.

Creating or sharing a workbook doesn't grant other users access to its connected semantic model. Review workbook sharing and data-handling requirements before distributing returned data. For shared source-access controls, see [Governance and security for Fabric IQ integrations](governance.md).

## Related content

- [Word, Excel, and PowerPoint Agents in Microsoft Copilot](/copilot/manage/wordexcelppt-agents).
- [Connect Excel to Power BI semantic models](/power-bi/collaborate-share/office-integration/service-connect-excel-power-bi-datasets).
- [Fabric IQ integrations overview](overview.md).
- [Fabric IQ in Microsoft 365 Copilot Chat](microsoft-365-copilot-overview.md).
- [Fabric IQ in Copilot Cowork](cowork-overview.md).
