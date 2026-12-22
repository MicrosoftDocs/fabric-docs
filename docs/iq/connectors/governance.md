---
title: Governance and security for Fabric IQ integrations
description: Learn about identity, semantic model AI access, capacity management, tenant settings, information protection, and data processing for Fabric IQ Power BI integrations.
author: PM-Sara
ms.author: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: concept-article
ms.date: 12/02/2026
ai-usage: ai-assisted
---

# Governance and security for Fabric IQ integrations

Fabric IQ Power BI integrations use the signed-in user's existing access to reports and semantic models. Connecting a client or sharing an agent doesn't grant access to its source data.

This article summarizes the controls available to administrators, model owners, and compliance teams. Identity and Power BI permissions apply to the source data. Tenant settings, information protection, and data handling depend on the integration and its host.

## Governance at a glance

Use the control that matches your goal:

| Goal | Control | Managed by |
| --- | --- | --- |
| Restrict access to source data. | Power BI permissions, row-level security (RLS), and object-level security (OLS). | Workspace administrators and model owners. |
| Control AI access for read-only users. | **Copilot and Microsoft's MCP tools** on each semantic model, for supported experiences. | Users with Write permission on the model. |
| Identify trusted and AI-ready content. | Endorsement and **Approved for Copilot**. | Content creators and administrators. |
| Enable an integration or its discovery capabilities. | The relevant Fabric, Microsoft 365, and Microsoft Entra settings. | Tenant and identity administrators. |
| Manage query resource usage and capacity utilization. | Semantic model workload settings on Premium or Fabric capacity, and surge protection on supported Fabric capacities. | Capacity administrators. |
| Govern conversations and downstream content. | Microsoft Purview capabilities supported by the host, or the connected client's controls. | Compliance administrators and client owners. |
| Control data processing across geographies. | The applicable metadata-sharing and processing settings. | Fabric administrators. |

## Identity and source permissions

Fabric IQ queries Power BI as the signed-in user. Existing permissions, RLS, and OLS restrict the returned data. Different users can receive different answers to the same question.

Each person who uses an Agent Builder agent needs their own permission and licensed access to its Power BI content. Sharing an agent doesn't share data access.

The direct Fabric IQ MCP server uses delegated Microsoft Entra authentication with `Item.Read.All` and `Item.Execute.All`. Service-principal and application-only authentication aren't supported. Discovery, metadata, value-search, and query operations use the caller's permissions; there's no administrator-impersonation path. For consent requirements, see [Authenticate](fabric-iq-mcp.md#authenticate).

> [!NOTE]
> This article covers the Power BI Fabric IQ integrations. Foundry can also connect to MCP servers for other Fabric item types, with different authentication and capacity requirements. Follow the [Foundry integration guide](/azure/foundry/agents/how-to/tools/fabric-iq) for the selected endpoint.

## Control AI access to a semantic model

Users with Write permission on a semantic model can control whether read-only users can use AI on that model and its related reports.

The **Copilot and Microsoft's MCP tools** setting is in the **Copilot** section of the model settings pane. Its description is "Allow any person with only read permissions to use AI (for example, Copilot, Microsoft's MCP tools) on this model and its related reports." On the full model settings page, look under **Explore and AI access**.

The setting is enabled by default. The Power BI documentation lists supported Copilot consumption surfaces, Microsoft 365 Copilot Chat and Cowork, data agents, and remote Microsoft MCP tools. For the supported experiences and current configuration guidance, see [Control Copilot access for semantic models](/power-bi/create-reports/copilot-semantic-models#control-copilot-access-for-semantic-models).

When you turn the setting off:

- Read-only users can't use the model through supported Copilot or remote Microsoft MCP experiences. The entry point can be hidden, disabled, or show an access message.
- In supported multi-model experiences, restricted models and reports are excluded from search results for all users, including users with Build or Write permission.
- Users with Build or Write permission can still use supported direct-access methods, such as navigating to the model or report URL or manually attaching content. Use the reference methods supported by the host.
- Users can continue to use other eligible models in experiences that support multiple models.

The setting isn't inherited between semantic models. If one model is built on another, configure AI access separately for each model.

Consider restricting read-only AI access for development copies, duplicate models, or models that aren't ready for AI consumption. This setting doesn't revoke ordinary Power BI access or replace RLS and OLS. Test both read-only and Build or Write users in the integration you plan to deploy.

## Discovery and trust

Endorsement helps identify trusted content. **Approved for Copilot** identifies semantic models prepared for AI consumption. These signals aren't the same as permission to use a model.

| Control | Purpose | Access implications |
| --- | --- | --- |
| Endorsement. | Identify content as Promoted or Certified. | Doesn't grant or revoke data access. |
| **Approved for Copilot**. | Mark a semantic model as prepared for Copilot consumption. | Can affect discovery where approved-item filtering is supported; doesn't grant data access. |
| **Copilot and Microsoft's MCP tools**. | Control read-only users' AI access in supported experiences. | Disabling it restricts AI use and discovery as described in the previous section. |

During its preview, Microsoft Copilot in Power BI and Fabric honors **Only show approved items in the standalone Copilot in Power BI experience**. Don't treat approval as a universal AI access block. For that preview's behavior, see [Security, permissions, and governance](copilot-power-bi-fabric.md#security-permissions-and-governance).

For discovery guidance, see [Find content with Fabric IQ item search](item-search.md). For model preparation, see [Prepare your data for AI](/power-bi/create-reports/copilot-prepare-data-ai).

## Tenant settings

Tenant settings control different parts of the experience. Check the product's prerequisites before enabling an integration or changing a setting.

| Setting or control | Where | Effect and scope |
| --- | --- | --- |
| **Fabric data available in M365 Copilot**. | Microsoft 365 admin center. | Controls Fabric context in Copilot Chat, Cowork, and Agent Builder. The embedded Power BI and Fabric guide calls it **Fabric data available in Microsoft Copilot**. See each host's prerequisites. |
| **Share Fabric data with your Microsoft 365 services**. | Fabric admin portal. | Controls proactive metadata sharing for Microsoft 365 discovery and attachment experiences. Turning it off doesn't block explicit references to supported content by link or name. |
| **Data sent to Azure OpenAI can be processed outside your capacity's geographic region, compliance boundary, or national cloud instance**. | Fabric admin portal. | Required for Chat data answering, Agent Builder, and the embedded Microsoft Copilot experience when the Fabric tenant is outside the United States or European Union. |
| **Users can use Copilot and other features powered by Azure OpenAI**. | Fabric admin portal. | A prerequisite for the Microsoft Copilot entry point in Power BI and Fabric. |
| **Make Microsoft Copilot available in Power BI and Fabric**. | Fabric admin portal. | Controls visibility of the embedded entry point for its configured users. See the embedded guide for rollout defaults and transition dates. |
| **Only show approved items in the standalone Copilot in Power BI experience**. | Fabric admin portal. | Restricts standalone Copilot discovery to approved items and is honored by Microsoft Copilot in Power BI and Fabric during preview. |
| User consent for `Item.Read.All` and `Item.Execute.All`. | Microsoft Entra admin center. | Controls consent to the delegated permissions required by Fabric IQ MCP. Administrators can restrict user consent or require approval. |
| Agent Builder access, sharing, and publishing. | Microsoft 365 admin center. | Controls who can build agents and how agents can be shared or published. |

For metadata-sharing properties and geographic controls, see [Share data with your Microsoft 365 services](../../admin/admin-share-power-bi-metadata-microsoft-365-services.md). Don't apply that setting as a general enablement switch for direct MCP clients.

The **Users can use the Power BI Model Context Protocol server endpoints (preview)** tenant setting controls the Power BI model authoring MCP experience. It doesn't enable or disable the read-only Fabric IQ MCP server.

Use the product guides for configuration:

- [Copilot Chat tenant settings](microsoft-365-copilot-overview.md#tenant-settings).
- [Cowork tenant settings](cowork-overview.md#tenant-settings).
- [Agent Builder permissions and administrative controls](agent-builder-overview.md#permissions-and-administrative-controls).
- [Microsoft Copilot in Power BI and Fabric prerequisites](copilot-power-bi-fabric.md#prerequisites).
- [Fabric IQ MCP authentication](fabric-iq-mcp.md#authenticate).

## Sensitivity labels and Microsoft Purview

Information protection depends on the host. Don't assume that every integration applies the same conversation label, export behavior, or data loss prevention (DLP) behavior.

| Integration | Documented behavior for Power BI content |
| --- | --- |
| Copilot Chat. | The conversation takes the most restrictive sensitivity label from the content used. Content created from the conversation inherits that label. DLP policies can prevent Copilot from processing labeled Power BI content. |
| Copilot Cowork. | The conversation takes the most restrictive label. Emails, meeting invites, and files created from it inherit that label. DLP against Fabric content isn't currently supported. |
| Microsoft Copilot in Power BI and Fabric. | Microsoft Purview information protection, DLP, and auditing apply according to the supported capabilities and your policy configuration. |

For details, see [Copilot Chat sensitivity labels](microsoft-365-copilot-overview.md#sensitivity-labels), [Cowork sensitivity labels](cowork-overview.md#sensitivity-labels), [Cowork limitations](cowork-overview.md#current-limitations), and [Microsoft Purview DLP for Microsoft Copilot and Copilot Chat](/purview/dlp-microsoft365-copilot-location-learn-about).

For Agent Builder, review the [Agent Builder guidance](/plugins/agent-builder) and validate the capabilities required by your compliance policies. Don't assume that a separate MCP client inherits Microsoft 365 conversation labels or DLP enforcement. Review how the client stores, processes, and shares returned data.

## Data processing and residency

Power BI data answering in Copilot Chat, Agent Builder, and Microsoft Copilot in Power BI and Fabric requires Azure OpenAI processing in the United States or European Union. Fabric tenants outside these geographies must enable the cross-geography processing setting. For details, see [Copilot and Agent admin settings](../../admin/service-admin-portal-copilot.md#data-sent-to-azure-openai-can-be-processed-outside-your-capacitys-geographic-region-compliance-boundary-or-national-cloud-instance).

Metadata sharing with Microsoft 365 has separate geographic controls. Allowing cross-geography metadata sharing isn't the same as allowing cross-geography Azure OpenAI processing.

The Power BI Fabric IQ integrations require a home tenant in a region with broad Fabric support, rather than a Power BI-only region. For the current region list, see [Fabric region availability](../../admin/region-availability.md#all-workloads). The Fabric IQ MCP server isn't available in sovereign clouds.

Microsoft 365 Copilot's handling of prompts, responses, and grounding data is described in [Data, privacy, and security for Microsoft Copilot](/copilot/plan/microsoft-365-copilot-privacy).

When you connect an MCP client, the client receives query results. Evaluate that client's processing and storage locations, retention, and data-use terms before connecting it to sensitive content. Microsoft 365 Copilot's data-handling commitments aren't a substitute for reviewing another host's terms.

## Manage capacity utilization

Fabric IQ queries consume resources on the capacity that hosts the semantic model, just as queries from report interactions do. On Premium or Fabric capacity, query execution counts as interactive usage. More Copilot questions can increase that workload even when the host's AI usage is covered by its own licensing or billing.

The semantic model currently doesn't differentiate these queries by their origin for capacity management. You can't configure a separate Copilot-only query budget or use these workload settings to limit Copilot while leaving report queries unaffected. Instead, use the existing controls for resource-intensive queries, regardless of whether a report or Copilot generates them.

### Limit resource-intensive queries

On Power BI Premium or Fabric capacity, capacity administrators can configure semantic model workload settings:

| Setting | What it controls |
| --- | --- |
| **Query Memory Limit (%)**. | Memory available to an individual DAX or MDX query, helping limit the impact of memory-intensive calculations on other users. |
| **Query Timeout (seconds)**. | How long an individual query can run. This isn't a time budget for an entire Copilot conversation or a sequence of queries. |
| **Max Result Row Count**. | The number of rows a DAX query can return. |
| **Max Intermediate Row Set Count**. | The number of intermediate rows a DirectQuery query can fetch from its data source. |

These are the same controls used to manage the impact of resource-intensive or poorly designed reports. They also apply to queries generated through Copilot. Limits can cause queries to fail rather than complete, and tighter limits can affect existing reports and other clients. Test changes with representative report and Copilot queries, monitor utilization, and tune the settings for your workload.

For configuration steps, supported SKUs, defaults, and limitations, see [Power BI semantic model workload settings](../../enterprise/powerbi/service-admin-premium-workloads.md#power-bi-settings).

### Use surge protection for capacity and workspace load

On supported Fabric capacities, [surge protection](../../enterprise/surge-protection.md) provides additional controls:

- **Capacity-level surge protection** rejects new background operations when configured thresholds are reached, helping preserve resources for interactive workloads. Because Fabric IQ queries are interactive, this isn't a direct limit on Copilot query volume.
- **Workspace-level surge protection** limits workspace consumption and can block a workspace that exceeds its threshold. Blocking affects supported report and Copilot operations in that workspace, not just one source of queries.

Surge protection isn't a guarantee against interactive delays or rejections. Fabric evaluates workspace consumption periodically, and operations already in progress can continue reporting usage after the configured threshold is reached. Use surge protection alongside query limits, model optimization, and capacity sizing rather than as a Copilot-specific spending control.

### Shared capacity versus customer-managed capacity

Pro workspaces on shared capacity remain subject to standard Power BI service limits, but don't provide customer-configurable capacity workload settings or Fabric surge protection. To manage these controls for content currently on shared capacity, provision a Fabric F SKU and assign the workspace to that capacity. Buying a Pro license alone doesn't provide these controls.

This is a capacity-management choice, not an additional capacity requirement for using the Power BI Fabric IQ integrations. Existing Power BI Premium capacities provide the applicable workload settings; Fabric surge protection is supported only on Fabric SKUs.

## Monitor and audit

Use the reporting surface that matches the activity:

| What to monitor | Where |
| --- | --- |
| Query execution, compute consumption, and throttling on Premium or Fabric capacity. | [Microsoft Fabric Capacity Metrics app](../../enterprise/metrics-app.md). Fabric IQ data extraction is part of the "interactive queries" category. |
| Copilot adoption and prompt activity. | In the Microsoft 365 admin center, select **Reports** > **Usage** > **Microsoft Copilot**. Check the report's licensed population rather than assuming it covers every user. |
| Copilot interactions for compliance investigations. | Microsoft Purview Audit, when auditing is enabled and the experience is supported. |
| Agent or client consumption. | The host product's usage and billing reports. |

For Microsoft 365 compliance capabilities, see [Microsoft Copilot data protection and auditing](/microsoft-365/copilot/microsoft-365-copilot-architecture-data-protection-auditing).

## Governance checklist

Before deploying an integration:

- Confirm each user's source permissions and licensed access.
- Test RLS and OLS with the users and roles that consume the model.
- Decide which models allow read-only AI access, and configure each model separately.
- Prepare and endorse trusted content without treating endorsement as an access control.
- Review the host's tenant settings and cross-geography requirements.
- For content on Premium or Fabric capacity, test query resource limits and review utilization. On supported Fabric capacities, evaluate surge protection without treating it as a Copilot-only limit.
- Validate sensitivity-label, DLP, and downstream-content behavior in the chosen host.
- Review connected clients' data-handling terms and enable supported auditing.

## Related content

- [Find content with Fabric IQ item search](item-search.md).
- [Use Copilot with semantic models](/power-bi/create-reports/copilot-semantic-models).
- [Fabric IQ in Microsoft 365 Copilot Chat](microsoft-365-copilot-overview.md).
- [Fabric IQ in Copilot Cowork](cowork-overview.md).
- [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md).
