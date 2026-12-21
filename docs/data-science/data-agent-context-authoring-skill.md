---
title: Context authoring skill for a Fabric data agent
description: Learn about the context authoring skill for setting up context for a Fabric data agent.
author: midesa
ms.author: midesa
ms.date: 12/11/2026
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

You can use the skill to save topics directly on a semantic model item or save query templates for a SQL or semantic model source in a data agent. These are separate authoring targets, even if the data agent uses the same semantic model.

| Context type | Purpose | Semantic model items | SQL sources in Data Agent | Semantic model sources in Data Agent |
|---|---|---|---|---|
| Topics | Organize business definitions, calculation rules, and query guidance by subject. | Yes | No | No |
| Query templates | Pair natural-language questions with reusable, parameterized query patterns. | No | Yes | Yes |

> [!NOTE]
> The skill doesn't support context authoring for graph models, Ontology, Azure AI Search, or unstructured data sources.

## What the skill uses to generate context

When generating query templates and topics, the skill uses your business requirements, source schema, and existing query patterns to ground its suggestions. The available information depends on the data source, your permissions, and the inputs you provide. You can start with a business question or ask the skill to build on existing context.

| Starting point | How to use it |
|---|---|
| Business requirement | Describe the question, metric, filters, expected output, and grain (what each result row represents) in natural language. |
| Source schema | Ask the skill to inspect the selected tables and propose recurring question patterns based on their tables and columns. |
| Existing example queries | For SQL sources in a data agent, ask the skill to review existing natural-language question and SQL query pairs and identify reusable query patterns. |
| Successful query history | Where query history is available for a SQL source in a data agent, ask the skill to identify repeated successful business-query patterns, excluding data previews and schema probes. |
| Semantic model and report context | Ask the skill to use existing measures, relationships, hierarchies, data types, formats, business definitions, and filter values. For reports, include relevant pages, visual titles, fields, filters, groupings, sort order, and level of detail. |
| Verified answers | For a semantic model source in a data agent, ask the skill to use verified answers as a starting point for reusable query templates without changing their intended business meaning. |

You can provide additional business guidance to refine the generated context. Review and validate the suggested topics and query templates before saving them.

## Use the context authoring skill

In your AI tool's chat, describe what you want to create or improve.

The following example prompts are starting points, not a complete list of ways to use the skill. Adapt them to your data and goals, and use follow-up prompts to refine the results.

### Query templates

Use the skill to turn business questions and query patterns into reusable query templates for SQL or semantic model sources in a data agent. Specify the data agent and source, and include the expected calculation logic, filters, and parameters.

Example prompts:

- "Suggest query templates for the sales lakehouse source in my Sales data agent."
- "Draft a SQL query template for the sales warehouse source in my Sales data agent. Show monthly net sales for a date range and region the user specifies. Exclude canceled orders."
- "Draft a DAX query template for the Sales semantic model source in my Sales data agent. Use the existing revenue measure and let the user specify how many top products to return."
- "Review this query and help turn it into a reusable query template. Suggest example questions it should answer, identify parameters, and flag any business rules I need to clarify."

### Topics

Use the skill to create topics directly on a semantic model item. The skill doesn't author topics for SQL or semantic model sources in a data agent.

Example prompts:

- "Draft a revenue topic for the Sales semantic model. Use these business definitions to explain net revenue, returns, and discounts. Flag missing details instead of assuming calculation rules."
- "Review the topics on the Sales semantic model. Suggest clearer definitions for active customers and new customers."

## Related content

- [Data agent context](data-agent-context.md).
- [Build agent with AI for data agent](data-agent-creator-agent-overview.md).
