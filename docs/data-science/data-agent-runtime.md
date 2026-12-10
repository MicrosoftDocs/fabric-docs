---
title: Fabric data agent runtime
description: Learn the difference between the standard and preview Fabric data agent runtimes.
ms.author: midesa
author: midesa
ms.reviewer: jonburchel
ms.topic: concept-article
ms.date: 10/22/2026
ai-usage: ai-assisted
---

# Fabric data agent runtime

Every Fabric data agent runs on a *runtime*. The runtime determines the agent's core components: the orchestration, planning, and routing logic, along with the built-in query-generation tools that translate natural-language questions into queries against your data sources.

:::image type="content" source="media/data-agent-runtime/data-agent-runtime-switch.png" alt-text="Screenshot of the Fabric data agent runtime selector showing the standard and preview runtime options." lightbox="media/data-agent-runtime/data-agent-runtime-switch.png":::

Fabric offers two runtimes:

- **Standard runtime** — the generally available (GA) runtime, optimized for stable, predictable behavior.
- **Preview runtime** — a runtime with the latest improvements and modifications to core components (for example, the built-in query-generation tools or the agent's routing logic), before those changes graduate to GA.

The runtime you choose determines how and when changes to the agent's core components reach your agent. It doesn't determine which data sources you can add. NL2SQL, schema object descriptions, and topics are generally available on the standard runtime. NL2SQL is the default SQL query-generation tool. Additional SQL improvements, including templates and improved datetime awareness, are available only on the preview runtime.

> [!IMPORTANT]
> Model upgrades to the underlying large language model (LLM) are applied consistently across both the standard and preview runtimes. Runtime selection doesn't control which model the data agent uses.

## Standard runtime

The standard runtime is the GA runtime and is the default for new data agents. It contains the generally available implementations of the agent's core components, including:

- Built-in query-generation tools that translate natural-language questions into queries against supported data sources, including Lakehouse, Data Warehouse, SQL Database, Mirrored Database, Eventhouse KQL Database, and Power BI semantic model.
- The core agent orchestration, planning, and routing logic.

The standard runtime supports the following context configurations:

- [Static example queries](data-agent-example-queries.md), which pair sample questions with complete queries to demonstrate query patterns.
- [Topics](data-agent-topics.md), which organize up to 1 million characters of guidance by subject for SQL data sources.
- [Schema object descriptions](data-agent-schema-object-descriptions.md), which add business context for tables, columns, and other SQL schema elements.
- [Data agent instructions, data source instructions, and data source descriptions](data-agent-context.md), which guide the agent's responses, query generation, and source selection. Support varies by data source type.

Updates to the standard runtime are infrequent. Changes land here only after they pass validation in the preview runtime and graduate to GA. Choose the standard runtime for production data agents where consistent behavior and minimal churn between releases are important.

## Preview runtime

The preview runtime contains the latest improvements to the built-in tools and orchestration before they reach general availability (GA). These updates can include:

- New built-in tools that aren't yet available on the standard runtime.
- Modifications and quality improvements to existing built-in tools, such as updates to how the agent generates or validates queries for a given data source.
- Changes to the agent's core orchestration, planning, or routing logic.

Updates to the preview runtime are more frequent, and behavior can change between releases. Choose the preview runtime when you want to evaluate upcoming changes, validate that your agents continue to work as expected, or provide feedback on improvements before they reach GA.

### What's currently in the preview runtime

The preview runtime includes the following updates. This list changes as new improvements land and as existing ones reach GA.

| Improvement | Feature | Description |
|---|---|---|
| Templates for SQL query generation | [Templates (preview)](data-agent-example-queries.md#templates-preview) | Templates remain available only on the preview runtime. |
| Improved datetime awareness | [Datetime awareness in NL2SQL (preview)](data-agent-sql-sources.md#datetime-awareness-preview) | Improves awareness of the user's time zone and handling of time zone conversions when generating SQL queries. |
| More accurate complex question handling | [Advanced DAX generation (preview)](semantic-model-best-practices.md#advanced-dax-generation-preview) | DAX generation reasons across multiple steps, inspects results, resolves ambiguity, and refines its approach to answer complex questions more accurately. |
| More reliable filter generation | [Advanced DAX generation (preview)](semantic-model-best-practices.md#advanced-dax-generation-preview) | DAX generation searches values within semantic model columns to identify the correct filter values and generate more reliable queries. |
| Improved cross-source joins | [Ontology as context](data-agent-ontology-sources.md) | Improves responses to questions that require joining data across multiple sources within an Ontology. |
| Larger query results | - | The data agent can return up to 1,000 rows from a query, up from 25. |

You can also switch a data agent to the preview runtime programmatically by using the Fabric data agent Python SDK:

```python
data_agent = FabricDataAgentManagement(data_agent_name)

# Switch to the preview runtime
data_agent.update_configuration(enable_preview_features=True)
config = data_agent.get_configuration()
print(f"Preview runtime enabled: {config.enable_experimental_features}")

# Switch back to the standard runtime
data_agent.update_configuration(enable_preview_features=False)
config = data_agent.get_configuration()
print(f"Preview runtime enabled: {config.enable_experimental_features}")
```

> [!NOTE]
> The runtime that a published data agent uses is set by the agent's configuration at the time of publishing. If you publish a data agent while it's configured to use the preview runtime, the published version continues to run on the preview runtime until you republish the agent with a different runtime selection.


## Related content

- [Fabric data agent concepts](concept-data-agent.md)
- [Add data sources in Fabric data agent](data-agent-add-datasources.md)
- [Data agent context](data-agent-context.md)
