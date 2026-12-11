---
title: Configure semantic model sources in Fabric data agent
description: Learn best practices for configuring Power BI semantic models to maximize accuracy and relevance when using them with Fabric data agent.
ms.author: vimeland
author: virginiaroman
ms.reviewer: pareshm
ms.topic: concept-article
ms.collection: ce-skilling-ai-copilot
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Configure semantic model sources in Fabric data agent

Fabric data agent uses generative AI to let teams ask natural language questions over Power BI semantic models and receive context-rich answers without writing complex DAX queries.

The quality of those answers depends on how well you prepare your data sources and agent. While data agent also supports lakehouses, warehouses, eventhouses, and ontologies, this guide focuses on best practices for configuring Power BI semantic models to improve accuracy and relevance.

<a id="advanced-dax-generation-preview"></a>

## How data agent answers questions over semantic models

When a user asks a question, the data agent selects a source, executes a DAX query, and presents the results:

1. **Select the source.** The agent identifies the relevant data source using the question, source descriptions, schema, and agent instructions.

1. **Query the semantic model.** The agent follows one of two paths:

   **a. Advanced DAX generation.** When a new query is needed, the DAX tool reasons through the question in multiple steps, using model metadata and active source configurations to identify relevant measures, columns, and business rules. Instance value indexing helps it find column values for accurate filters. The tool generates, validates, and executes DAX, and can inspect results to refine its approach. This capability is generally available in the standard runtime.

   **b. Query templates (preview).** When the question matches a parameterized example query, the agent identifies the parameter values, fills them into the authored DAX, and executes it directly. It doesn't generate a new query. Matching nonparameterized examples run the saved query without parameter substitution.

1. **Present the answer.** The agent uses the query results to provide a response.

> [!NOTE]
> Instance value indexing currently requires the semantic model's [Q&A setting](/power-bi/natural-language/q-and-a-data-sources) to be enabled. This setting is enabled by default for Import and Direct Lake models. Since Q&A retires in December 2026, a replacement setting will support instance value indexing after retirement, and this article will be updated with the new configuration steps.

## Configuration previews

Two capabilities are available in preview:

- **Semantic model configurations:** Select tables and columns, and add a data source description and instructions directly in the data agent.
- **Example queries and query templates:** Provide static DAX queries or query templates, which are a form of example query that uses parameters. When a question matches, the agent runs the static query as authored or fills in the template's parameters and runs it without generating new DAX.

## Choose where to configure your source

You can configure a semantic model source directly in the data agent or continue using existing [Prep data for AI](/power-bi/create-reports/copilot-prepare-data-ai) settings in the model.

:::image type="content" source="media/data-agent-semantic-model-sources/semantic-model-configuration-decision.png" alt-text="Decision flowchart showing how to choose between configuration in the data agent, with an import if Prep data for AI settings exist, and shared configuration on the model using Prep data for AI." lightbox="media/data-agent-semantic-model-sources/semantic-model-configuration-decision.png":::

**No Prep for AI settings?** Start configuring the source in the data agent right away. You don't need to set up Prep for AI first.

**Already using Prep for AI?** No import is required to keep using it. Until you import, its AI data schema, AI instructions, and verified answers continue to apply, and you can't configure this source in the data agent. Import the supported settings to enable source configuration in the data agent.

> [!IMPORTANT]
> Import changes which configurations this data agent uses for the semantic model source. After import, the agent no longer reads Prep data for AI settings from that model, including verified answers. It uses only the source configurations in the data agent. Later edits in Prep data for AI don't automatically update the agent; import again to bring in supported settings.

## Configure the source in the data agent (preview)

Use this path if the model has no Prep data for AI settings or you've imported its supported settings.

### Requirements and temporary limitations

- **Write permission on the semantic model is initially required** to configure the source in the data agent.
- **Hidden columns aren't yet supported in data agent schema selection.** Don't rely on selecting hidden columns for the agent. If hidden columns are required, you might continue using Prep data for AI.

### How to use each configuration

| Configuration | What it does | What to put here |
| --- | --- | --- |
| **Data agent instructions** | Guide how the agent interprets user intent, prioritizes sources, handles common question types, and presents responses. | The agent's objective, source routing rules, shared terminology, and response guidelines. For example: "Help users analyze sales performance. Use the Sales model for revenue and the Inventory warehouse for stock levels. Present a short summary followed by a table." |
| **Data source description** | Provide high-level context that helps the agent decide whether this model is the right source for a question. | What the model contains, the questions it can answer, and business context that distinguishes it from other sources. For example: "Sales revenue, returns, and quota attainment by region and fiscal period. Use for sales performance analysis, not inventory balances." |
| **Data source instructions** | Guide how the DAX tool interprets and queries this semantic model after the agent selects it. Provide model-specific context that isn't clear from the schema or metadata. | Business definitions, preferred measures, relevant tables and relationships, and default filters or date fields. For example: "For sales questions, use Net Sales rather than Gross Sales. Use Order Date unless the user asks about shipping. The fiscal year starts in July." |
| **Schema selection** | Focus the source on the tables and columns relevant to its intended questions. | Select the sales and region tables and the columns needed for the agent's scope. Exclude unrelated objects that might add noise. |
| **Example queries and query templates** | Capture the intended query logic using static queries or query templates. A question match runs the authored DAX directly, with parameter values filled in for templates, rather than generating new DAX. | Representative business questions paired with tested DAX, including the intended measures, groupings, filters, sorting, and output columns. Use a static query for a fixed scenario, such as net sales by region in a specific fiscal year. Use a query template with parameter definitions when values should vary, such as "What are the top [N] products by revenue in [region] for [fiscal year]?" Define matching boundaries so questions requiring different metrics or detail don't use the template. |
| **Topics (not yet available for semantic model sources)** | Let the agent search large sets of subject-specific guidance and send only relevant sections to the query-generation tool. Available for SQL sources on the standard and preview runtimes. | Detailed business definitions and query rules organized under descriptive Markdown headings, such as customer retention or inventory. Keep each topic self-contained, including relevant fields, relationships, filters, and calculations. Put rules needed for every query in data source instructions instead. For semantic model sources, use data source instructions for now. |

Keep model-specific query rules in **data source instructions**, not data agent instructions. Keep the **description** focused on what the source contains, rather than detailed calculation rules.

For general configuration guidance, see [Data agent context](data-agent-context.md).

### Select a focused schema

Select the tables and columns needed to answer the questions your agent is intended to handle. Avoid including the entire model by default.

- Remove unrelated objects and fields with overlapping meanings.
- Make the intended business metrics easy to identify. For example, clarify whether "sales" means Net Sales or Gross Sales.
- Check dependencies when narrowing the schema, and test questions that use dependent measures or columns.

Schema selection helps focus the agent. It doesn't replace semantic model permissions or security.

<a id="add-a-description-and-source-instructions"></a>

### Add a description and source instructions (preview)

**Data source description:** Summarize what the model contains and when to use it, so the agent can distinguish it from other sources.

Example description:

```text
Sales revenue, returns, and quota attainment by region and fiscal period.
Use for sales performance analysis, not inventory balances.
```

**Data source instructions:** Define model-specific business rules and query guidance that aren't clear from the model metadata.

Example instructions:

```text
For sales questions, use the Net Sales measure, not Gross Sales.
Use Order Date unless the user asks about shipping.
The fiscal year starts in July.
A top performer is a sales representative with quota attainment of at least 110%.
```

Use specific field and measure names. Avoid long, conflicting rules. Instructions guide interpretation; they don't guarantee that every generated query follows every rule.

For more details, see [Data source instructions](data-agent-context.md#data-source-instructions).

<a id="add-example-queries"></a>

### Add example queries (preview)

Pair a representative question with a tested DAX query. Use examples for common questions or calculations where the intended query needs to be explicit.

Example queries can be static queries or query templates. Static queries run as authored. Query templates are a form of example query that uses parameters to reuse the same query structure with different values.

**When a question matches an example, the agent uses the authored query directly. It doesn't generate a new DAX query for that match.** These examples aren't just suggestions for generating different queries.

For a static example query, the query is fixed. For questions that vary by values such as region or year, use a query template.

If no example matches, the agent generates DAX using the model metadata and the active configurations.

For more details, see [Add example queries](data-agent-example-queries.md).

### Use query templates (preview)

A query template is an example query with parameters. By using a query template, the agent can reuse the same authored query structure with values from a matching question.

| Example type | Example question | What happens on a match |
| --- | --- | --- |
| Static query | "What were net sales in France in fiscal year 2026?" | Runs the saved DAX query for that question. |
| Query template | "What were net sales in [region] in fiscal year [year]?" | Fills the region and year parameters and runs the saved query structure. No new DAX is generated. |

Use a template when the calculation stays the same and only parameter values change. Test multiple values and question phrasings to confirm that matching and parameter selection produce the intended results.

Draft DAX templates with [Build agent with AI](data-agent-creator-agent-overview.md) or the [context authoring skill](data-agent-context-authoring-skill.md#query-templates). You can also author the DAX and parameter definitions manually.

## Import from Prep data for AI

Import supported settings from an existing model to use them as a starting point for data agent source configurations. The import process copies the settings without changing anything on the semantic model. You can then customize the copied content in the data agent independently.

| Prep for AI configuration | Imported into the data agent |
| --- | --- |
| AI data schema | Schema selection |
| AI instructions | Data source instructions |
| Verified answers | Not imported |

Data agent data source instructions support up to 15,000 characters.

1. Open the semantic model source in your data agent and use the option to import from Prep data for AI.
1. Review the imported schema and instructions, including any columns affected by the hidden-column limitation.
1. Add a source description and example queries as needed. Use **Build agent with AI** or the context authoring skill to recreate required verified-answer scenarios as example queries. Verified answers aren't converted automatically.
1. Test questions that previously relied on Prep data for AI, especially verified answers.

**You can import from Prep data for AI as many times as needed.** Each import brings supported settings into the data agent; it doesn't turn live use of Prep data for AI back on. Importing configurations overwrites any existing configurations in the agent for that model. Review the resulting source configurations and retest after importing.

The switch applies to this data agent's use of the semantic model source. Prep data for AI remains a model-level configuration for other experiences that use it, such as Microsoft Copilot.

### Move verified-answer scenarios to query templates

Verified answers aren't imported or automatically converted. Use [Build agent with AI](data-agent-creator-agent-overview.md) or the [context authoring skill](data-agent-context-authoring-skill.md#query-templates) to draft parameterized example queries from verified-answer scenarios. You can also recreate them manually as tested DAX. Preserve the original visual's measures, groupings, and filters, and parameterize values that should vary between questions. Review the resulting DAX and test it against the original scenario before using it.

A more direct conversion path is planned as a separate feature. It isn't part of the current Prep data for AI import.

## Keep using Prep data for AI without importing

If your model has Prep data for AI settings and you haven't imported them, you can continue configuring the model in **Prep data for AI** in Power BI. Its settings still apply to this data agent. Source configuration in the data agent isn't available until you import.

| Setting | Recommended use |
| --- | --- |
| [AI data schema](/power-bi/create-reports/copilot-prepare-data-ai-data-schema) | Select the tables, columns, and measures relevant to your agent. Keep the agent's table selection aligned with this schema and check object dependencies. |
| [AI instructions](/power-bi/create-reports/copilot-prepare-data-ai-instructions) | Define model-specific terminology, preferred measures, date defaults, and business rules. Keep agent-wide routing and formatting guidance in data agent instructions. |
| [Verified answers](/power-bi/create-reports/copilot-prepare-data-ai-verified-answers) | Configure common questions using appropriate report visuals and complete trigger questions. Use five to seven natural phrasings and up to three filters where useful. |

For data agent, verified answers use the trigger questions and visual properties, such as columns, measures, and filters, to guide DAX generation. The agent doesn't return the Power BI visual itself. **This differs from data agent example queries, which run authored DAX directly on a match.**

Don't use hidden columns in verified answers. If you rename referenced tables, columns, or measures, update and save the verified answer again.

The focused-schema and clear-instruction guidance in this article applies to both paths: use AI data schema and AI instructions before import, or schema selection and data source instructions in the agent after import.

## Prepare the underlying semantic model

Source configurations don't replace a well-designed model. These practices apply whether you use Prep data for AI or configurations in the data agent.

- **Use a star schema.** Define clear fact and dimension tables and relationships. Avoid wide, pivoted structures that make DAX harder to generate correctly.
- **Use business-friendly names and descriptions.** Prefer `Total Revenue` to `TR_AMT`. If you can't rename objects, use descriptions and synonyms to explain them.
- **Create explicit measures.** Define the business calculations users need instead of relying on implicit aggregations. Set appropriate default summarization on numeric columns.
- **Optimize performance.** Review expensive DAX, high-cardinality columns, unnecessary objects, and incorrect data types. Slow model queries also mean slow agent responses.
- **Review report metadata.** Use descriptive visual titles and relevant fields and filters in connected reports. Report visual metadata can help ground DAX generation.

For model checks, use [Best Practice Analyzer and Memory Analyzer](/power-bi/transform-model/service-notebooks). See also [Optimize semantic model performance](/training/modules/optimize-semantic-model-performance/).

## Common pitfalls to avoid

| Pitfall | What to do instead |
| --- | --- |
| Assuming Prep for AI and data agent source configurations combine after import | Treat import as a switch. After import, the agent uses only its source configurations, not the model's Prep for AI settings. |
| Expecting verified answers to survive import | Recreate needed scenarios as data agent example queries and test them. Verified answers aren't imported or used after the switch. |
| Expecting a template to generate new DAX | Use templates for a stable query structure with varying parameter values. A match runs the authored query with parameters filled in. |
| Including duplicate, overlapping, or unnecessary measures | Focus the schema on business metrics. Distinguish similar measures and remove irrelevant helper objects from the AI-facing scope. |
| Omitting descriptions for tables, columns, and measures | Add descriptions to explain each object's purpose, business meaning, and intended use so the DAX tool can interpret the model accurately. |
| Leaving date fields ambiguous | State when to use Order Date, Ship Date, fiscal periods, or calendar periods in the active source or AI instructions. |
| Putting model-specific measure or DAX guidance in data agent instructions | Put model-specific query rules in data source instructions or, before import, AI instructions in Prep data for AI. Reserve data agent instructions for agent-wide guidance, such as source routing and response formatting. |
| Writing conflicting or overly complex instructions | Keep rules short and consistent with example queries or, before import, verified answers. |
| Relying on hidden columns | Account for the schema-selection limitation and avoid hidden-column references in verified answers. |
| Skipping validation after schema, model, or configuration changes | Review the executed DAX and compare results with known answers. Retest after imports and model changes. |

## Test before sharing

Start with a small set of representative questions and expected answers. Check source routing, selected measures, date filters, and the executed DAX, not just the wording of the response.

Include common questions, ambiguous business terms, and variations that exercise example-query matching and template parameters. If you imported, include questions that previously depended on verified answers.

Adjust the active configuration, then retest with stakeholders. Use [data agent evaluations](evaluate-data-agent.md) for repeatable checks and [source control and deployment pipelines](data-agent-source-control.md) to manage validated changes.

## Additional resources

- [Fabric data agent concepts documentation](concept-data-agent.md)
- [Fabric-toolbox with checklist and notebooks](https://github.com/microsoft/fabric-toolbox/tree/main/samples/data_agent_checklist_notebooks)
- [Prepare your data for AI in Power BI](/power-bi/create-reports/copilot-prepare-data-ai)
- [Optimize your semantic model for Copilot](/power-bi/create-reports/copilot-evaluate-data)
- [Optimize semantic model performance - Training](/training/modules/optimize-semantic-model-performance/)
- [FAQ for Prep for AI](/power-bi/create-reports/copilot-prepare-data-ai-faq)
