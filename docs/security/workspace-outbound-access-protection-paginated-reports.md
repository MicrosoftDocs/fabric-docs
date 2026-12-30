---
title: Workspace outbound access protection for paginated reports
description: Learn how workspace outbound access protection controls data connections from Power BI paginated reports.
author: shivamprasad
ms.author: shivamprasad
ms.reviewer: kayu
ms.topic: concept-article
ms.date: 12/18/2026
no-loc:
  - Microsoft Fabric
  - Power BI
#customer intent: As a workspace admin or report author, I want to configure outbound access protection for paginated reports so that their data connections follow workspace network policies.
ai-usage: ai-assisted
---

# Workspace outbound access protection for paginated reports

Workspace outbound access protection (OAP) controls outbound data connections from paginated reports in a protected workspace. When you enable workspace OAP, it blocks data connections by default. Workspace admins can use data connection rules to allow approved connections.

Paginated reports use different connection rules from interactive Power BI reports. For interactive reports, see [Workspace outbound access protection for Power BI reports](workspace-outbound-access-protection-power-bi-reports.md).

## How paginated reports make outbound connections

A report definition language (RDL) file defines the report's data sources, dataset queries, and references to other resources. When the Power BI service processes and renders the report, it retrieves the data needed to produce the report.

Paginated reports can make outbound data connections through the following paths:

- **Data sources**: The service uses the report's connection information to connect to a source and run dataset queries. Depending on the source, it connects directly, uses a configured data gateway, or delegates the query to Power Query Online (PQO).
- **Power BI semantic models**: The report connects to a semantic model and queries it for report data instead of querying the model's underlying data sources directly.

The report-to-model connection and the semantic model's own data source connections are separate. Allowing a paginated report to query a semantic model doesn't configure outbound access for the model's underlying sources. The OAP settings of the workspace that contains the semantic model govern those connections. For more information, see [Workspace outbound access protection for semantic models](workspace-outbound-access-protection-semantic-models.md).

## Configure data connection rules

Configure an exception for each approved data connection that the report requires. Select the connector that corresponds to the report data source.

| Data source | Connector to use in workspace OAP settings |
|---|---|
| Azure SQL | **SQL Server** |
| Power BI semantic model | **Analysis Services** |
| Power Query Online (PQO) | The connector used by the PQO connection. |
| Snowflake | **Snowflake** |
| Other database sources | The connector specific to the data source. |

For instructions on adding connector rules and endpoint or workspace exceptions, see [Create an allow list using data connection rules](workspace-outbound-access-protection-allow-list-connector.md).

> [!IMPORTANT]
> For paginated reports that connect to Power BI semantic models, use the **Analysis Services** connector in workspace OAP settings.

## Configure outbound access protection for paginated reports

1. Review the prerequisites and enable OAP for the workspace by following [Enable workspace outbound access protection](workspace-outbound-access-protection-set-up.md).

1. Add a data connection rule for each approved data source that the paginated report uses.

1. Allow up to 30 minutes for workspace OAP settings to propagate to paginated reports.

1. Run the report in the protected workspace. Verify that approved data connections work and that connections without an exception are blocked.

## Considerations and limitations

- **Maps and external images aren't supported**: Workspaces with OAP enabled don't support paginated reports that use maps or external images.
- **Dynamic dataset binding isn't supported**: Workspaces with OAP enabled don't currently support [dynamic dataset binding](/javascript/api/overview/powerbi/bind-report-datasets) for paginated reports.
- **Custom code that accesses external resources isn't supported**: Workspaces with OAP enabled don't support paginated reports that include custom code that accesses external resources, such as Visual Basic .NET code in the report's `<Code>` element that calls an external URL. Data connection rules don't apply to custom code, so you can't add an exception for these calls.
- **Propagation can take up to 30 minutes**: Changes to workspace OAP settings can take up to 30 minutes to take effect for paginated reports. Allow for this delay before validating policy changes.

For limitations that apply across workloads, see [Workspace outbound access protection overview](workspace-outbound-access-protection-overview.md#considerations-and-limitations).

## Related content

- [Workspace outbound access protection overview](workspace-outbound-access-protection-overview.md)
- [Enable workspace outbound access protection](workspace-outbound-access-protection-set-up.md)
- [Create an allow list using data connection rules](workspace-outbound-access-protection-allow-list-connector.md)
- [Workspace outbound access protection for semantic models](workspace-outbound-access-protection-semantic-models.md)
- [Supported data sources for Power BI paginated reports](/power-bi/paginated-reports/paginated-reports-data-sources)
