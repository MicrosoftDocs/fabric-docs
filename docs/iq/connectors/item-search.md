---
title: Find content with Fabric IQ item search
description: Learn how Fabric IQ integrations find Power BI content, how to reference a report directly, and how metadata and access controls affect discovery.
author: PM-Sara
ms.author: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: concept-article
ms.date: 11/25/2026
ai-usage: ai-assisted
---

# Find content with Fabric IQ item search

Most data questions don't start with a report name. When you ask about revenue in a region last quarter, the agent first needs to find Power BI content that can answer your question. Fabric IQ integrations help you find reports and semantic models that you have permission to use.

Copilot Chat, Copilot Cowork, Microsoft Copilot in Power BI and Fabric, and Microsoft 365 Agent Builder can discover Power BI content. MCP clients use the Fabric IQ server's discovery tools. How you search, the content you can find, and the reference methods you can use depend on the integration.

This article focuses on Power BI reports and semantic models. Don't assume that discovery of reports in Power BI apps or other Fabric item types works the same way in every host.

## Search or reference content directly

If you don't know which report to use, ask a natural-language question with business context. For example, ask "Find reports about Q4 revenue over time" instead of "Q4."

When you know the source, reference it explicitly. The following table describes how Copilot Chat handles different ways you reference content:

| How you reference content | What happens |
| --- | --- |
| Ask a question without naming a report. | Copilot searches for related Power BI content and can use a relevant report and semantic model to answer. |
| Name a report in your prompt. | Copilot searches for a matching report. Fuzzy matching tolerates small differences, but similar report names can make the match ambiguous. |
| Paste a supported report's browser URL. | Copilot uses the referenced report. Open the report and copy the resolved URL from the browser address bar, not a share link. |
| Attach a report. | Copilot uses the selected report as context. The attachment menu includes reports you viewed recently. |
| Paste a semantic model's browser URL. | Copilot answers against the model directly, without report visuals as grounding. Semantic models don't appear in the attachment menu. |

In Copilot Chat, reports in workspace apps support browser URLs, attachments, and name search. For reports in org apps, attach or name the report; pasting a link isn't supported. Attaching or linking content doesn't limit the answer to that source. Copilot can combine it with other Microsoft 365 context.

For other integrations, follow their supported methods:

- [Cowork](cowork-overview.md#ground-a-cowork-chat-in-power-bi-data) supports attaching, linking, or naming reports, and queries semantic models through those reports.
- [Agent Builder](agent-builder-overview.md#configure-the-agents-purpose-and-instructions) uses the Fabric capability to discover content. Configure the agent's purpose and instructions rather than adding MCP tool names.
- [Microsoft Copilot in Power BI and Fabric](copilot-power-bi-fabric.md#what-you-can-do) supports referencing content from its embedded entry point.
- [Fabric IQ MCP](fabric-iq-mcp.md#available-tools) exposes `DiscoverArtifacts` for name search and `ResolveFabricItem` for supported item URLs. The calling agent decides when to use these tools. The direct MCP server doesn't support reports in Power BI apps.

## Metadata and relevance

Descriptive metadata helps people and agents distinguish between similar items. Fabric shares report metadata with Microsoft 365, including item names, descriptions, workspace names, page names, visual titles, and field names used in reports. It also shares usage signals, such as report views.

The **Share Fabric data with your Microsoft 365 services** tenant setting controls this background sharing through Microsoft Graph. It affects discovery and the attachment menu in Microsoft Copilot experiences. Turning it off doesn't prevent you from explicitly referencing supported content by link or name. For the shared properties and geographic controls, see [Share data with your Microsoft 365 services](../../admin/admin-share-power-bi-metadata-microsoft-365-services.md).

Cowork discovery uses a semantic index and signals such as endorsement, cross-item relationships, and recent usage. A report you open frequently and a trusted report with a similar name can both be candidates. Provide the business question and a distinctive report name to help the agent select the intended source.

The [standalone Power BI Copilot search documentation](/power-bi/create-reports/copilot-search-new-content#find-content-through-metadata) describes additional metadata and relevance signals for that experience, including model descriptions, verified answers, favorites, popularity, app distribution, and **Approved for Copilot** status. Don't treat that list as a tool contract or a guaranteed ranking order for every Fabric IQ integration.

Item discovery and value search serve different purposes. Discovery identifies a report or model. Value search finds exact stored values, such as customer or product names, after the agent selects content. For the direct MCP tools, see [Available tools](fabric-iq-mcp.md#available-tools).

## Access and discovery controls

Discovery doesn't grant access to content. You need permission and licensed access to the report or semantic model that you ask about. A model marked as discoverable isn't a substitute for access to its data.

The semantic model's **Copilot and Microsoft's MCP tools** setting is a separate AI access control. In supported experiences, turning it off prevents read-only users from using AI on the model and its related reports. In supported multi-model experiences, restricted models and reports are excluded from search for all users, including users with Build or Write permission. Those users can still use supported direct-access methods. See [Control AI access to a semantic model](governance.md#control-ai-access-to-a-semantic-model).

During its preview, Microsoft Copilot in Power BI and Fabric also honors **Only show approved items in the standalone Copilot in Power BI experience**. See [Discovery and trust](governance.md#discovery-and-trust) for the difference between approval and AI access.

Search isn't a security boundary for hidden fields. Use permissions, row-level security (RLS), and object-level security (OLS) to protect data. The standalone Power BI search article documents its own hidden-field, group-access, and model-discovery limitations; consult the integration's guide rather than assuming those limitations apply identically to other hosts.

## Make content easier to identify

Creators and model owners can help users and agents find the intended source:

- Give reports and semantic models clear, distinctive names.
- Add natural-language descriptions that explain their business purpose.
- Use descriptive page names and visual titles.
- Describe tables, columns, and measures with the business terms people use.
- Endorse trusted content and prepare models for AI consumption.
- Add verified answers for common questions.
- Retire stale or duplicate reports that users might confuse with production content.

For model preparation, see [Prepare your data for AI](/power-bi/create-reports/copilot-prepare-data-ai) and [Optimize your semantic model for Copilot](/power-bi/create-reports/copilot-evaluate-data).

In Copilot Chat, you can also save a memory that identifies your preferred reports. For details, see [How to ask questions about Power BI data](microsoft-365-copilot-overview.md#how-to-ask-questions-about-power-bi-data).

## If the expected report isn't selected

Try these checks before changing tenant settings:

- Open the expected report in Power BI to confirm your access and identify the correct source.
- Name, attach, or link the report by a method that your integration supports. Use its resolved browser URL instead of a share link.
- State that you want an answer based on Power BI data. General questions in Microsoft Copilot can also be answered from email, Teams, or other sources.
- Ask the model owner to check the AI access setting. Ask an administrator to check metadata sharing if the report is missing from discovery or the attachment menu.
- Validate the answer against the report, including the filters, time period, and model refresh status.
- Send feedback through the host's feedback control. Include the expected report name or link and explain what source the answer used instead.

Changes to content and discovery aren't always immediate. Copilot Chat's first question against a report can take longer while the content is indexed. The standalone Power BI search article describes update timing for its own index; it isn't a refresh-time guarantee for Fabric IQ integrations.

## Related content

- [Governance and security for Fabric IQ integrations](governance.md).
- [Fabric IQ in Microsoft 365 Copilot Chat](microsoft-365-copilot-overview.md).
- [Fabric IQ in Copilot Cowork](cowork-overview.md).
- [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md).
- [Find content using Power BI Copilot search](/power-bi/create-reports/copilot-search-new-content).
