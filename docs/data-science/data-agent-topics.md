---
title: Use topics in a Fabric data agent
description: Learn how to use topics to provide large, topic-based instructions for NL2SQL in a Fabric data agent.
ms.author: midesa
author: midesa
ms.reviewer: midesa
ms.topic: how-to
ms.date: 08/31/2026
ai-usage: ai-assisted
---

# Use topics in a Fabric data agent

By using topics, you can provide large, topic-based instructions that help a Fabric data agent generate SQL. Instead of sending all topic content with every question, the data agent searches the content and provides the NL2SQL tool with only the parts that are relevant to the question.

Use topics when you have a large set of guidance that you can organize by subject. For example, you can create separate topics for sales, inventory, and customer retention, and then provide the business definitions and query guidance that apply to each subject.

## Topics and data source instructions

Topics and data source instructions provide different kinds of context to query-generation tools:

| Configuration | How the data agent uses it | When to use it |
|---|---|---|
| Topics | The data agent searches the topic content and sends the relevant sections to NL2SQL. | Use for large instructions that you can divide into subjects and that you need only when a question relates to a subject. |
| Data source instructions | The data agent sends the instructions to the query-generation tool every time it uses the data source. | Use for rules and context that must apply to every question sent to the data source. |

For example, put an organization-wide fiscal-year definition in data source instructions if every query must use it. Put detailed guidance for calculating customer retention in a customer retention topic if the guidance is needed only for questions about retention.

You can use topics and data source instructions together. When a question requires both, NL2SQL receives the data source instructions and the relevant topic content.

## Add topic-based instructions

You can add multiple topics to each supported SQL data source by writing instructions in the editor or importing Markdown (`.md`) files. Each data source supports up to 1 million characters of topic content.

1. Open your Fabric data agent, and select a SQL data source.
1. In the data source configuration, open **Data source topics**.
1. Write your topic-based instructions in the editor, or select **Insert from file** to import instructions from a Markdown (`.md`) file. Use Markdown headings to organize the content within each topic.
1. Repeat for any additional topics you want to add to the data source.
1. Save the data agent configuration.
1. Test questions that map to individual topics and questions that require more than one topic.

   :::image type="content" source="media/data-agent-topics/data-agent-topics.png" alt-text="Screenshot of multiple data source topics and the editor showing Markdown instructions, Insert from file, and an outline." lightbox="media/data-agent-topics/data-agent-topics.png":::

## Structure topic content

Keep each topic focused on one subject, and use descriptive Markdown headings to organize its guidance. Include the definitions, organization-specific business logic, table relationships, and mappings the agent needs to answer variations of questions about that subject.

The following example brings retention guidance together in one topic. The table names, business rules, and region mappings are illustrative. Replace them with your organization's definitions and schema.

```md
# Customer retention

## Description

Use this topic for questions about retained customers, customer churn,
renewals, and retention comparisons across regions.

---

## Tables and relationships

- CustomerSubscription has one row per subscription, with CustomerId,
  StartDate, CancellationDate, and PlanType.
- Customer has one row per CustomerId, with CountryCode.
- Join CustomerSubscription.CustomerId to Customer.CustomerId.
- Count distinct CustomerId values, not subscriptions.

## Organization-specific business rules

- Include only subscriptions where PlanType is 'Paid'. Exclude trials
  and internal accounts, which use other PlanType values.
- A subscription is active on a reporting date when StartDate is on or
  before that date and CancellationDate is null or after that date.
  CancellationDate is the effective cancellation date, not the request date.
- A customer is active if they have at least one active paid subscription.
- A customer who cancels one subscription but keeps another isn't churned.

## Reporting period and calculations

- Use the requested reporting start and end dates. If no period is given,
  use the first and last dates of the last completed calendar month.
- The starting cohort is customers active on the reporting start date.
- Retained customers are members of that cohort who are also active on
  the reporting end date.
- Churned customers are members of that cohort who aren't active on
  the reporting end date.
- Retention rate = retained customers / starting cohort customers * 100.
- Churn rate = churned customers / starting cohort customers * 100.
- Return a null rate when the starting cohort is empty.
- Exclude customers acquired after the start date from both rates.
- These are customer-count metrics, not revenue retention metrics.

## Region mappings

- Use Customer.CountryCode, not billing currency, to assign regions.
- Map US and CA to North America.
- Map DE, FR, and GB to Europe.
- Map AU, IN, and JP to Asia Pacific.
- Group all other or missing country codes under Other or unknown.
- Treat "NA" as North America, "EU" as Europe, and "APAC" as Asia Pacific.
- Use the same region mapping for the starting cohort and retained counts.

## Question variations

- For "How many customers stayed?", return the retained customer count.
- For "What percentage left?", return the churn rate.
- For "Compare retention in EU and NA", calculate each region's rate
  using its own starting cohort, not the global starting cohort.
- For "Show monthly retention trends", calculate a separate starting
  cohort and retention rate for each month.
- For renewal or revenue retention questions, ask for the relevant
  definition rather than substituting the customer retention rate.
```

This structure keeps retention definitions and regional rules in the same topic, so the agent can retrieve the relevant guidance for different retention questions without including unrelated subjects.

## Review retrieved topics in run steps

After you test a question, review the **Open Data Source Topic** run step to see which topic content the data agent selected. The input shows the heading path and the reason the topic was selected. The output shows the instructions provided to NL2SQL.

:::image type="content" source="media/data-agent-topics/data-agent-topics-run-step.png" alt-text="Screenshot of the Open Data Source Topic run step showing the selected heading path and retrieved instructions." lightbox="media/data-agent-topics/data-agent-topics-run-step.png":::

## Best practices

- Use headings that match the terms people use in their questions.
- Keep each topic self-contained. Include the relevant business definitions, tables, columns, relationships, filters, and calculation rules under the same topic heading.
- Use subheadings to separate related scenarios within a broad topic.
- Put rules that must apply to every SQL question in data source instructions instead of repeating them in multiple topics.
- Avoid duplicating or contradicting guidance across topics and data source instructions.
- Test direct questions, alternate phrasings, and questions that require content from multiple topics.

## Related content

- [Data agent context](data-agent-context.md)
- [Add and configure data sources in a Fabric data agent](data-agent-add-datasources.md)
- [Fabric data agent runtime](data-agent-runtime.md)
- [SQL sources in a Fabric data agent](data-agent-sql-sources.md)