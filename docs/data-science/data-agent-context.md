---
title: Data agent context
description: Learn what context you can provide to Fabric data agents, including schema selection, instructions, descriptions, example queries, and topics.
ms.author: midesa
author: midesa
ms.reviewer: midesa
ms.topic: concept-article
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Data agent context

A data agent uses context to interpret natural-language questions, select data sources, and generate queries. You can provide context through schema selection, instructions, descriptions, example queries, and topics. Use these inputs to explain your organization's terminology, business logic, and reporting rules so the agent can produce more accurate and relevant answers.

Provide agent-level context for guidance that applies across data sources, and data source-level context for guidance specific to one source. This article describes each type of context and how the agent uses it.

## How to provide context

You can provide context in three ways:

- **Supply context manually.** Import supported files, copy and paste existing content, or use the inline editors in the data agent to write and edit context.
- **Use Build agent with AI.** Describe what you want the agent to answer, explore your data with the assistant, and review its suggested context updates before applying them. For details, see [Build agent with AI](data-agent-creator-agent-overview.md).
- **Use the context authoring Fabric skill.** Author context from a supported AI coding tool, such as a CLI, Visual Studio Code, or GitHub, by using the context authoring skill in [skills-for-fabric](https://github.com/microsoft/skills-for-fabric).

## Types of context

Use the following context types to guide how the data agent interprets questions, selects data sources, and generates queries.

### Data agent schema selection

Schema selection controls which objects in a data source the data agent can use to answer questions. The selected schema provides context for query generation and limits generated queries to approved objects.

After you add a data source, use the **Explorer** to review and select its available objects. You can:

- Search for a specific schema element.
- Use checkboxes to select individual elements.
- Select a parent-level item to automatically select all its child items.
- Choose **Select all** to make all available elements in the data source available to the data agent.

The objects you can select depend on the data source type. For the schema selection options available for each type, see [Add and configure data sources in a Fabric data agent](data-agent-add-datasources.md).

Select only the objects that the data agent needs to answer its intended questions. A focused schema reduces ambiguity, helps the agent route questions to the appropriate data source, and improves query generation. For more guidance, see [Best practices for improving data agent query generation](data-agent-configuration-best-practices.md#limit-the-selected-schema).

:::image type="content" source="./media/how-to-create-data-agent/data-agent-table-selection-and-search.gif" alt-text="Screenshot showing how to search, select a single table, and select multiple elements at once." lightbox="./media/how-to-create-data-agent/data-agent-table-selection-and-search.gif":::

### Data agent instructions

Data agent instructions guide the agent in generating accurate and relevant responses to user questions. These instructions can specify which data sources to prioritize, outline how to handle certain types of queries, and provide helpful terminology or context for interpreting user intent.

Use this recommended format to write effective agent-level instructions:

```md

## Objective
// Describe the overall goal of the agent. 
// Example: "Help users analyze retail sales performance and customer behavior across regions."

## Data sources
// Specify which data sources the agent should consider, and in what order of priority.
// Example: "Use 'SalesLakehouse' for product and transaction data. Use 'CRMModel' for customer demographics."

## Key terminology
// Define terms or acronyms the agent may encounter in user queries.
// Example: "'GMV' refers to Gross Merchandise Value."

## Response guidelines
// Set expectations for how the agent should format or present answers.
// Example: "Present results as a short summary followed by a table of the supporting data."


```

:::image type="content" source="media/how-to-create-data-agent/configuration-agent-instructions.png" alt-text="Screenshot of adding data agent level instructions to the data agent" lightbox="media/how-to-create-data-agent/configuration-agent-instructions.png":::

### Data source instructions

The agent uses data source instructions when it routes a question to a specific data source. These instructions give the agent the context it needs to create precise queries in SQL, DAX, or KQL, so it can retrieve accurate information.

Include general knowledge and requirements that the agent needs every time it queries this data source, such as data freshness, datetime handling, and important table relationships. Put topic-specific business definitions and query guidance in topics instead, and use schema object descriptions to explain individual tables and columns.

Use the following example as a starting point, and replace the details with requirements for your data source:

```md
## General knowledge
- Data is refreshed daily at 06:00 UTC. Don't describe results as real-time.

## Table relationships
- Join tables by both TenantId and the record key. Record keys aren't unique
  across tenants.
- Orders.CustomerId references Customers.CustomerId within the same TenantId.

## Datetime requirements
- Timestamp columns store UTC values unless noted otherwise.
- Orders.OrderCreatedTime stores Pacific Standard Time (PST, UTC-08:00)
  year-round, without daylight saving adjustments. Convert date boundaries
  to PST before filtering this column.

## Fiscal year
- The fiscal year starts on July 1 and ends on June 30.
- Fiscal years are named for the year they end. For example, FY2027 runs
  from July 1, 2026, through June 30, 2027.
```

:::image type="content" source="media/how-to-create-data-agent/configuration-data-source-instructions.png" alt-text="Screenshot of adding data source level instructions to the data agent" lightbox="media/how-to-create-data-agent/configuration-data-source-instructions.png":::

### Data source description

Data source descriptions provide high-level context that helps the data agent route questions. Summarize what the data source contains, the types of questions it can answer, and any business-specific nuances that distinguish it from other sources. The agent uses this information during its reasoning process to determine which source is the most relevant to a user's query.

:::image type="content" source="media/how-to-create-data-agent/configuration-data-source-description.png" alt-text="Screenshot of adding data source descriptions to the data agent." lightbox="media/how-to-create-data-agent/configuration-data-source-description.png":::

> [!NOTE]
> The data agent also considers metadata such as the description, schema, and example queries to determine which data source to use when answering a particular question.

### Data source example queries

Example queries, also known as few-shot examples, provide concrete query patterns as context. Use them to demonstrate the tables, joins, filters, and calculations the agent should reference when generating queries.

Example queries can be:

- **Static queries.** Pair a sample question with a complete query to demonstrate the expected tables, joins, filters, and calculations. Static queries are available on the standard and preview runtimes.
- **Query templates (preview).** Provide reusable query patterns for related questions with varying inputs, such as a region or reporting period. Templates help provide faster, more consistent answers and are available only on the [preview runtime](data-agent-runtime.md#preview-runtime).

For details, see [Example queries](data-agent-example-queries.md).

:::image type="content" source="media/how-to-create-data-agent/data-agent-adding-examples-sql.png" alt-text="Screenshot of adding example queries to the data agent" lightbox="media/how-to-create-data-agent/data-agent-adding-examples-sql.png":::

### Schema object descriptions

For SQL data sources, schema object descriptions provide business context for tables, columns, and other elements in a data source schema. The data agent uses these descriptions to interpret large or ambiguous schemas and understand what each element represents, which helps it generate more accurate queries.

:::image type="content" source="media/how-to-create-data-agent/data-agent-schema-object-descriptions.png" alt-text="Screenshot of editing a table description in the Schema object descriptions pane of a data agent." lightbox="media/how-to-create-data-agent/data-agent-schema-object-descriptions.png":::

To learn how to add and manage descriptions, see [Add schema object descriptions](data-agent-schema-object-descriptions.md).

### Topics

Topics provide large, topic-based instructions to NL2SQL. The data agent searches the instructions for content relevant to a user's question and sends only the matching sections to the NL2SQL tool.

Use topics when your instructions are large, can be organized by subject, and apply only when a question relates to that subject. Use data source instructions instead for context and rules that you must send whenever the agent queries the data source.

:::image type="content" source="media/data-agent-topics/data-agent-topics.png" alt-text="Screenshot of the Data source topics editor showing Markdown topic instructions and an outline." lightbox="media/data-agent-topics/data-agent-topics.png":::

To learn how to organize and add topic-based instructions, see [Use topics in a Fabric data agent](data-agent-topics.md).

## Next steps

- [Data agent concept](concept-data-agent.md)
- [Add and configure data sources in a Fabric data agent](data-agent-add-datasources.md)