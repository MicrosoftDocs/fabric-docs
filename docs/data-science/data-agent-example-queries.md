---
title: Data Agent Example Queries
description: Learn how to provide example queries in Fabric data agent, including static queries and query templates on the preview runtime.
ms.author: midesa
author: midesa
ms.reviewer: midesa
ms.topic: concept-article
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Example queries

Example queries (also called "few-shot examples") give the Data Agent concrete patterns to learn from. They are sample questions and their corresponding query logic that creators supply to guide how the agent should respond. When a user asks a question against a data source, the Data Agent automatically retrieves the most relevant examples—typically the top four—and feeds them into its generation process. By referencing these examples, the agent can better understand the expected structure, filters, and joins, which helps it produce more accurate, consistent, and context-aware query results.

## Example query types and availability

Example queries can be static queries or query templates. The standard runtime supports the existing static example-query experience. On the preview runtime, this feature expands to support both types for SQL query generation.

| Runtime | Supported example query types |
|---|---|
| [Standard runtime](data-agent-runtime.md#standard-runtime) | Static queries: sample questions paired with complete queries. |
| [Preview runtime](data-agent-runtime.md#preview-runtime) | Static queries and query templates: reusable query patterns for related questions. |


## Provide example queries

When you provide example queries, include both a natural language question and its corresponding query answer. Each question should be unique to give the Data Agent a diverse set of reference points. The system validates each example query against the schema of the selected data source. The system doesn't send queries that don't pass validation to the agent. To ensure your examples are used, confirm they pass this validation step.

:::image type="content" source="media/how-to-create-data-agent/data-agent-adding-examples-sql.png" alt-text="Screenshot of adding example queries to the data agent." lightbox="media/how-to-create-data-agent/data-agent-adding-examples-sql.png":::

The following table shows which data sources support standard example queries in the Data Agent. These examples help guide the agent's query generation process by providing patterns and context.

| Data Source Type            | Supports Example Queries? |
|-----------------------------|---------------------------|
| Lakehouse                   | ✅ Yes                   |
| Warehouse                   | ✅ Yes                   |
| Eventhouse KQL Databases     | ✅ Yes                   |
| Semantic models             | ✅ Yes (preview)         |
| Ontology                    | ❌ No                    |

Use the **run steps** view to debug which example queries the system retrieved and applied to a user's question. This view is especially useful for confirming that the right examples are being used and for diagnosing why the system generates certain results. If the wrong examples appear, try refining your questions or adding clearer, more targeted examples.

:::image type="content" source="media/how-to-evaluate-data-agent/example-queries-run-steps.png" alt-text="Screenshot of the referenced example queries in the run steps." lightbox="media/how-to-evaluate-data-agent/example-queries-run-steps.png":::

## Static queries

A static example pairs a specific question with a complete query. Use it to demonstrate the expected tables, joins, filters, and calculations for that question.

For example, pair "What was total revenue in the North region during 2025?" with a query that calculates revenue using those specific region and year values.

:::image type="content" source="media/how-to-create-data-agent/data-agent-static-example-queries.png" alt-text="Screenshot of the Example queries editor showing a natural-language question paired with a static SQL query." lightbox="media/how-to-create-data-agent/data-agent-static-example-queries.png":::

> [!TIP]
> Use the Fabric data agent SDK to evaluate SQL examples, review feedback, detect conflicts, and understand validator scores. For the complete workflow and code examples, see [Validate example queries for a Fabric data agent](data-agent-validate-example-queries.md).

## Templates (preview)

Query templates are available only on the [preview runtime](data-agent-runtime.md#preview-runtime).

A query template provides a reusable query pattern for related questions whose inputs can vary, such as a region or reporting period. Use a template when you want to represent a common question pattern rather than only one specific question.

Templates help the data agent provide faster, more consistent answers by reusing query patterns across related questions.

For example, a revenue-by-region template can represent questions about different regions and reporting periods while capturing the same business calculation and join logic.

:::image type="content" source="media/how-to-create-data-agent/data-agent-query-template.png" alt-text="Screenshot of the query template editor showing a name, description, example questions, and query code." lightbox="media/how-to-create-data-agent/data-agent-query-template.png":::

## Best practices for writing example queries

When you create example queries for the Data Agent, follow best practices to ensure they provide clear, reliable guidance during query generation. Well-crafted examples help the agent understand how natural language questions translate into SQL/KQL logic, highlight complex joins or calculations, and improve the accuracy of its results. Use the following guidelines to make your examples more effective and representative of real user scenarios.

| Best practice | Why it matters |
|---------------|---------------|
| **Ensure questions clearly map to the query** | The Data Agent uses these examples to learn the pattern between the question and the resulting SQL/KQL. Ambiguity reduces accuracy. |
| **Include comments in the query to guide the agent** | Comments ( `-- substitute customer_id here`) help the agent understand where to substitute values or apply important logic. |
| **Highlight join logic or complex patterns** | Use example queries to show how to handle multi-table joins, aggregations, or other advanced logic that's hard to describe in plain instructions. |
| **Avoid overlap or contradictions** | Each example should be distinct and non-conflicting to give the agent a clear signal of how to behave. |
| **Use run steps to debug which examples are passed** | Run steps let you see which examples were retrieved for a given user question. If the wrong ones show up, adjust your questions or add more specific examples. |
| **Reflect real user behavior** | Add example queries that represent the kinds of questions your users ask to maximize relevance and accuracy. |

## Next steps

- [Data agent concept](concept-data-agent.md)
- [Data agent scenario](data-agent-scenario.md)
- [Sample notebook to validate example queries](https://aka.ms/fabric-data-agent-example-query-validator)
