---
title: SQL sources in Fabric data agent
description: Learn how NL2SQL translates natural-language questions into T-SQL in Fabric data agent, and which SQL improvements require the preview runtime.
ms.author: midesa
author: midesa
ms.reviewer: jonburchel
ms.topic: concept-article
ms.date: 08/31/2026
ai-usage: ai-assisted
---

# SQL sources in Fabric data agent

Fabric data agent lets you ask plain-language questions over SQL data in OneLake (lakehouses, warehouses, SQL databases in Fabric, and mirrored databases) and get back governed, read-only answers. Behind the scenes, the agent uses a built-in natural-language-to-SQL (NL2SQL) tool to translate each question into a T-SQL query, validate it against the schema you selected, and execute it through the source's SQL analytics endpoint.

NL2SQL draws on the schema selection, data source instructions, schema object descriptions, topics, and example queries that you provide for each SQL source. These capabilities are generally available on the [standard runtime](data-agent-runtime.md#standard-runtime). Additional SQL improvements, including templates and improved datetime awareness, are available only on the [preview runtime](data-agent-runtime.md#preview-runtime).

## NL2SQL

Natural-language-to-SQL query generation uses the context you configure for each SQL source:

1. It reads the selected schema and the data source instructions you provide.
1. It retrieves the top example queries that are most similar to the user's question, using vector similarity over your example query library.
1. It generates a SQL query grounded in that context, validates it against the approved schema, and executes it through the SQL analytics endpoint.

For details on the schema selection, data source instructions, and example queries that feed query generation, see [Add and configure data sources in Fabric data agent](data-agent-add-datasources.md).

NL2SQL uses multistep reasoning to generate queries over your SQL sources. Instead of generating the query in a single pass, it plans and executes several reasoning steps before returning a query. For example, it can inspect the schema, pick relevant examples, resolve ambiguous filter values, or ask a clarifying question before committing to a query.

:::image type="content" source="media/data-agent-runtime/data-agent-advanced-sql.gif" alt-text="Animated illustration of NL2SQL planning and executing several reasoning steps in a Fabric data agent before returning a T-SQL query." lightbox="media/data-agent-runtime/data-agent-advanced-sql.gif":::

NL2SQL provides the following query-generation capabilities on the standard runtime:

- **Follow example queries.** NL2SQL uses the patterns demonstrated in your example query library.
- **Explore data and use context.** NL2SQL can explore the selected data and use the schema, data source instructions, and example queries you provide to generate a query grounded in that context.
- **Resolve implied filters.** When a question implies multiple categorical or boolean filters rather than stating them explicitly, NL2SQL reasons through those filters to select appropriate values.
- **Handle ambiguous questions.** NL2SQL can detect ambiguity and ask you a clarifying question before generating SQL, reducing incorrect answers caused by misread intent.
- **Schema object descriptions.** Use [schema object descriptions](data-agent-schema-object-descriptions.md) to provide context for individual tables, columns, and other schema elements.
- **Topic-based instructions.** Use [topics](data-agent-topics.md) to organize up to 1 million characters of guidance by subject. The data agent finds the relevant sections and provides them to NL2SQL.

## SQL improvements in preview

The following SQL improvements are available only on the preview runtime:

- **Templates.** [Templates](data-agent-example-queries.md#templates-preview) remain in preview and aren't available on the standard runtime.
- **Improved datetime awareness.** See [Datetime awareness (preview)](#datetime-awareness-preview) for improvements to user time zone awareness and time zone conversions.

To use these improvements, switch your data agent to the preview runtime. Preview capabilities can change between releases. See [Fabric data agent runtime](data-agent-runtime.md) for how to switch runtimes and what else changes when you do.

### Datetime awareness (preview)

NL2SQL on the preview runtime provides improved awareness of the user's time zone and better handling of time zone conversions when generating SQL. These improvements help the tool interpret time-related questions in the user's local context and convert between time zones when needed.

For example, a question about "today's sales" can require different date boundaries in the user's time zone than in UTC. If your data stores timestamps in UTC, the query needs to account for that difference when filtering for a local calendar day.

To help the agent apply the correct datetime logic, use data source instructions or schema object descriptions to explain which time zone your timestamp columns use and any organization-specific reporting rules. Test questions that involve local dates and time zone conversions against your expected results.

## Related content

- [Add and configure data sources in Fabric data agent](data-agent-add-datasources.md)
- [Fabric data agent runtime](data-agent-runtime.md)
- [Fabric data agent concepts](concept-data-agent.md)
- [Example queries for Fabric data agent](data-agent-example-queries.md)
