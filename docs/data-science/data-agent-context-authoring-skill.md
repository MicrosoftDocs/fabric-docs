---
title: Context authoring skill for a Fabric data agent
description: Learn about the context authoring skill for setting up context for a Fabric data agent.
author: midesa
ms.author: midesa
ms.date: 11/17/2026
ms.topic: overview
ms.search.form: data agent
ai-usage: ai-assisted
---

# Context authoring skill for a Fabric data agent

Microsoft Fabric skills are reusable sets of skills that help AI assistants work with Fabric. They provide guidance on Fabric workloads, APIs, query patterns, and best practices so you can work from compatible AI tools, such as GitHub Copilot CLI, Visual Studio Code, and Claude Code. For more information, see the [Microsoft Fabric skills repository](https://github.com/microsoft/skills-for-fabric).

The context authoring skill helps you author [context for Fabric data agents](data-agent-context.md) from your AI assistant. Use it to help capture the knowledge and guidance your data agent needs to interpret questions and answer them using your data.

## Prerequisites

To use the context authoring skill, install the Fabric skills plugin in your AI tool. Follow the setup steps in [Install Skills for Fabric](../fundamentals/skills-for-fabric-install.md).

## Supported context types

The context authoring skill helps you create context based on the configurations supported by each data source. You can author the following types of context:

| Context type | Purpose | SQL | Semantic models |
|---|---|---|---|
| Schema object descriptions | Add business context to tables, columns, and other schema elements. | ✅ Yes | No |
| Topics | Organize detailed guidance into topics that the data agent can retrieve when generating queries. | ✅ Yes | ✅ Yes |
| Example queries/ query templates | Pair natural-language questions with queries or query templates that demonstrate business logic and query patterns. | ✅ Yes | ✅ Yes |

> [!NOTE]
> The skill doesn't support context authoring for graph models, Ontology, Eventhouse (KQL), or Azure AI Search and unstructured data sources.

## What the skill uses to generate context

When generating query templates, topics, and descriptions, the skill uses your business requirements, source schema, and existing query patterns to ground its suggestions. The available information depends on the data source, your permissions, and the inputs you provide. You can start with a business question or ask the skill to build on existing context.

| Starting point | How to use it |
|---|---|
| Business requirement | Describe the question, metric, filters, expected output, and grain (what each result row represents) in natural language. |
| Source schema | Ask the skill to inspect the selected tables and propose a small set of useful recurring question patterns. Use table and column details to inform descriptions and topics. |
| Existing example queries | For SQL sources, ask the skill to review existing natural-language question and SQL query pairs and identify reusable query patterns. |
| Successful query history | For supported SQL-source scenarios, ask the skill to identify repeated successful business-query patterns, excluding data previews and schema probes. |
| Semantic model and report context | Ask the skill to use existing measures, relationships, hierarchies, data types, formats, descriptions, business definitions, and filter values. For reports, include relevant pages, visual titles, fields, filters, groupings, sort order, and level of detail. |
| Verified answers | For semantic models, ask the skill to identify verified answers that can become reusable templates without changing their intended business meaning. |

You can provide additional business guidance to refine the generated context. Review and validate the suggested templates, topics, and descriptions before using them in your data agent.


## Use the context authoring skill

In your AI tool's chat, describe what you want to create or improve.

The following example prompts are starting points, not a complete list of ways to use the skill. Adapt them to your data and goals, and use follow-up prompts to refine the results.

### Query templates

Use the skill to help turn business questions and query patterns into reusable query templates for SQL sources or semantic models. Include the expected calculation logic, filters, and parameters.

Example prompts:

- "Suggest useful query templates for this lakehouse or semantic model: [name or link]."
- "Draft a SQL query template for monthly net sales by region. Let the user specify a date range and region. Exclude canceled orders."
- "Draft a DAX query template for the top products by revenue in my semantic model. Use the existing revenue measure and let the user specify the number of products."
- "Review this query and help turn it into a reusable query template. Suggest example questions it should answer, identify parameters, and flag any business rules I need to clarify."

### Topics and descriptions

Use topics to capture business definitions, calculation rules, and query guidance for SQL sources or semantic models. For SQL sources, use schema object descriptions to explain what tables and columns represent.

Example prompts:

- "Draft a revenue topic for my sales data source. Use these business definitions to explain net revenue, returns, and discounts. Flag missing details instead of assuming calculation rules."
- "Review the topics for my semantic model. Identify ambiguous business terms and suggest clarifications so the data agent can distinguish active customers from new customers."
- "Draft schema object descriptions for the tables and columns in my SQL sales source. Explain each table's grain, key columns, and relationships using the schema and business glossary I provide."

## Related content

- [Data agent context](data-agent-context.md).
- [Build agent with AI for data agent](data-agent-creator-agent-overview.md).
