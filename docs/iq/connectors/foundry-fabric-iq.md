---
title: Use Fabric IQ in Microsoft Foundry
description: Learn how to add Fabric IQ (OneLake Catalog) to a Microsoft Foundry agent, connect governed business data, configure instructions, and test grounded answers.
author: fabiovillatoroPM
ms.author: fvillatoro
ms.reviewer: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: how-to
ms.date: 11/18/2026
ai-usage: ai-assisted
---

# Use Fabric IQ in Microsoft Foundry

Use **Fabric IQ (OneLake Catalog)** to give a [Microsoft Foundry](/azure/foundry/what-is-foundry) agent governed access to business metrics from a Power BI semantic model. The Fabric IQ connection lets the agent use the semantic model's measures, hierarchies, and business logic to answer natural-language questions.

This focused getting-started flow shows how to connect a semantic model and verify a grounded response. For advanced Foundry capabilities, use the links in [Explore more scenarios](#explore-more-scenarios).

[!INCLUDE [Fabric feature-preview-note](../../includes/feature-preview-note.md)]

This article covers the Fabric IQ experience for Power BI semantic models. The OneLake Catalog uses a broader Fabric discovery experience, so it can also display data agents, ontologies, and other Fabric item types. Each supported item type has its own setup and runtime behavior. The semantic-model steps in this article don't apply to every item that the catalog can discover.

- To use a Fabric data agent through **Fabric IQ (OneLake Catalog)**, follow [Add Fabric data agents to a Foundry agent with Fabric IQ](../../data-science/data-agent-foundry-fabric-iq.md).
- To use an ontology, configure it as a Foundry IQ knowledge source by following [Build a Foundry IQ agent grounded in an ontology](../ontology/how-to-create-agent-foundry-iq.md).
- For other discovered Fabric items, use the tool or connection that explicitly supports that item type.

## Prerequisites

Before you begin, ensure you have the following items:

- An active [Microsoft Foundry project](/azure/foundry/how-to/create-projects). You need the **Foundry Project Manager** role to create the Fabric IQ connection. Assign the **Foundry User** role at project scope to the developer, the agent's runtime identity, and any user identity that participates in an OAuth flow.
- A deployed model for the agent. For Fabric IQ questions grounded in semantic models, use a recent model with strong reasoning capabilities.
- A tenant whose home region supports all Fabric workloads.
- Access to a Power BI semantic model.
- The licenses required to use Microsoft Foundry and access the semantic model.
- The same Microsoft Entra account signed in to Foundry and Fabric.

The connection uses your Microsoft Entra identity and existing Fabric permissions. It doesn't grant access to data that you can't otherwise access. Power BI row-level security (RLS) and object-level security (OLS) continue to apply. You don't need a workspace role or Build permission on the semantic model.

> [!IMPORTANT]
> When you connect Fabric IQ to Foundry, data can be sent outside the Azure compliance boundary and processed according to applicable service terms and data-handling policies. Processing location depends on the model endpoints and tools that you configure. Before deployment, review [Connect agents to Microsoft Fabric with Fabric IQ](/azure/foundry/agents/how-to/tools/fabric-iq) and [Data, privacy, and security for Foundry Agent Service](/azure/foundry/responsible-ai/agents/data-privacy-security), and confirm that the resulting data flows meet your organization's compliance and geographic-boundary requirements.

## Configure the agent

1. In the [Microsoft Foundry portal](https://ai.azure.com/nextgen), open a project, and create or open an agent.
1. On the **Playground** tab, select the model deployment that the agent should use.
1. In **Instructions**, describe the agent's purpose, when it should use Fabric IQ, and how it should present results.

   For example:

   ```text
   You are a tourism performance analyst. Use Fabric IQ with the Hawaii Tourism Spending Analysis semantic model for questions about visitor spending, trip length, visitor arrivals, and regional performance. Use governed measures from Fabric IQ, state the time period and filters used, and don't estimate values that aren't available. Include a link to the source when the tool provides one.
   ```

1. Expand **Tools**.

## Add Fabric IQ

1. Under **Tools**, select **Add**, and then select **Fabric IQ (OneLake Catalog)**.

   :::image type="content" source="media/foundry-agent-semantic-model/add-fabric-iq-tool.png" alt-text="Screenshot of the Add tools menu with Fabric IQ (OneLake Catalog) highlighted." lightbox="media/foundry-agent-semantic-model/add-fabric-iq-tool.png":::

1. In the OneLake Catalog, select **Filter**.
1. Under **Type**, select **Semantic model**.
1. Select the semantic model that you want the agent to use, and then select **Add**.

   :::image type="content" source="media/foundry-agent-semantic-model/select-semantic-model.png" alt-text="Screenshot of the latest OneLake Catalog discovery experience with the Semantic model filter selected and Hawaii Tourism Spending Analysis visible." lightbox="media/foundry-agent-semantic-model/select-semantic-model.png":::

1. Select **Save** to retain the instructions and Fabric IQ connection.

The catalog shows Fabric items that your signed-in identity can discover. For this article, select a semantic model that you can access. Catalog visibility and support by a particular Foundry tool are separate considerations.

## Test the agent

In the **Chat** pane, ask a question that Fabric IQ can answer from the selected semantic model. Start with a focused question that includes the metric and time period that you want to analyze.

For example:

```text
Use Fabric IQ to compare Hawaii tourism performance in 2017 with 2016. Report total visitor expenditures, visitor arrivals, average trip length, and spending per trip for both years, including the year-over-year percentages for 2017. Don't use web search for this answer.
```

:::image type="content" source="media/foundry-agent-semantic-model/test-semantic-model-agent.png" alt-text="Screenshot of verified Fabric IQ results comparing Hawaii tourism expenditures, visitor arrivals, average trip length, and spending per trip for 2016 and 2017." lightbox="media/foundry-agent-semantic-model/test-semantic-model-agent.png":::

Review the response before you publish the agent:

1. Confirm that the agent used **Fabric IQ (OneLake Catalog)**.
1. Verify the values, filters, and time periods against the source semantic model.
1. Confirm that the response includes a source link when the tool returns one.
1. Test questions with different measures and filters.
1. Test with users who have different Power BI permissions to confirm that RLS and OLS behave as expected.
1. Refine the agent instructions if it chooses the wrong data source, omits important context, or makes unsupported claims.

Agent responses can be incomplete or inaccurate. Verify important data and business decisions against the source content.

## Explore more scenarios

After you validate the core Fabric IQ flow, use the following Foundry capabilities as needed:

- Combine Fabric IQ with web search, code interpreter, MCP servers, OpenAPI connections, or other supported tools. For supported tools and reusable collections, see [What is Toolbox in Foundry?](/azure/foundry/agents/concepts/toolbox-overview)
- Reuse a governed collection of tools across agents by creating a [toolbox](/azure/foundry/agents/concepts/toolbox-overview).
- Evaluate tool selection, answer quality, failures, and latency with [Foundry observability](/azure/foundry/observability/concepts/trace-agent-concept).
- Distribute a tested agent by following [Publish agents to Microsoft Copilot and Microsoft Teams](/azure/foundry/agents/how-to/publish-copilot).
- Integrate the agent into an application with the [Foundry agents SDK or REST API](/azure/foundry/agents/concepts/runtime-components), or use an [agent-to-agent endpoint](/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint).
- Review server URLs, authentication options, code samples, and advanced configuration in [Connect agents to Microsoft Fabric with Fabric IQ](/azure/foundry/agents/how-to/tools/fabric-iq).

## Considerations and limitations

- The Fabric IQ connection is read-only. It doesn't create, update, or delete Power BI content.
- The semantic-model server used in this walkthrough supports Power BI semantic models. It doesn't support Power BI dashboards, paginated reports, or Power BI apps. Other Fabric items can expose separate hosted MCP servers through the OneLake discovery experience.
- Fabric IQ access to Power BI semantic models supports public network access only. For current network support by Fabric item type, see [Connect agents to Microsoft Fabric with Fabric IQ](/azure/foundry/agents/how-to/tools/fabric-iq#virtual-network-support).
- Responses depend on the semantic-model metadata, measures, relationships, and data that the connection identity can access.

## Related content

- [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md)
- [Connect agents to Microsoft Fabric with Fabric IQ](/azure/foundry/agents/how-to/tools/fabric-iq)
- [Add Fabric data agents to a Foundry agent with Fabric IQ](../../data-science/data-agent-foundry-fabric-iq.md)
- [Build a Foundry IQ agent grounded in an ontology](../ontology/how-to-create-agent-foundry-iq.md)
