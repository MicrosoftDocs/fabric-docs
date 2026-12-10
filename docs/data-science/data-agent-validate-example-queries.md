---
title: Validate example queries for a Fabric data agent
description: Learn how to validate example queries with the Fabric data agent SDK, review feedback, detect conflicts, and interpret validator scores.
ms.author: midesa
author: midesa
ms.reviewer: midesa
ms.topic: how-to
ms.date: 11/12/2026
ai-usage: ai-assisted
---

# Validate example queries for a Fabric data agent

The Fabric Data Agent SDK provides built-in tools to **evaluate and improve the quality of your example queries**. By using the `evaluate_few_shots` function, you can validate each natural-language/SQL pair to confirm it's clear, correct, and aligned with your data source schema. The SDK runs each example through the Data Agent's evaluation process and returns a detailed summary of which examples passed and which need refinement.

You can access these validation capabilities on the [standard runtime](data-agent-runtime.md#standard-runtime). For guidance on creating examples, see [Example queries](data-agent-example-queries.md).

> [!NOTE]
> This evaluation utility is currently available **only for SQL-based example queries**. KQL or other query types aren't yet supported.

## Prerequisites

Set up the [Fabric data agent Python SDK](fabric-data-agent-sdk.md) and configure a SQL data source for your data agent. The examples in this article assume that `datasource` refers to that configured data source.

## Provide example queries

```python
examples_to_add = {
    "What was total revenue for Product Alpha in Q1 2024?": "SELECT SUM(amount) AS revenue FROM sales WHERE product = 'Alpha' AND fiscal_quarter = '2024-Q1';",
}

# Add the examples to the datasource
try:
    datasource.add_fewshots(examples_to_add)
    print(f"Added {len(examples_to_add)} few-shot examples to the datasource")
except Exception as e:
    print(f"Note: {e}")
    print("Few-shots may already exist in the datasource")
```

## Evaluate through SDK

By reviewing the success rate and feedback, you can iteratively adjust your examples—clarifying questions, improving SQL logic, or adding comments—so the Data Agent learns from higher-quality patterns and produces more accurate results for new questions.

```python
# Evaluate few-shot examples using the Data Agent SDK.
# This runs validation on your natural-language/SQL pairs and returns a summary of results.
result = datasource.evaluate_few_shots(batch_size=20)


# Print out the overall success rate of your examples.
# This shows how many examples passed validation vs. the total tested.
print(f"Success rate: {result.success_rate:.2f}% ({result.success_count}/{result.total_examples})")

```

## Track feedback

After running the validator, you get a clear breakdown of which examples **passed** and which **failed**. This feedback makes it easy to identify strengths and weaknesses in your few-shot examples.

- **Success cases:** Examples where the SQL matched the expected answers. These examples are strong references you can model future examples after.
- **Failure cases:** Examples where the SQL didn't match the expected answer, or where the question/query pair might be unclear or invalid. Review and refine these cases.

```python
# Access success and failure cases as pre-computed Pandas DataFrames
success_df = result.success_cases
failure_df = result.failure_cases

print("Success Cases:")
display(success_df)  # Shows examples where the SQL matched the user question

print("Failure Cases:")
display(failure_df)  # Shows examples that need review or improvement
```

Use this feedback to **iterate and improve** your example queries. Regularly strengthening weaker examples helps the Data Agent produce more accurate SQL and answers over time.

:::image type="content" source="media/how-to-evaluate-data-agent/fabric-data-agent-sdk-validator.png" alt-text="Screenshot of example query validator results." lightbox="media/how-to-evaluate-data-agent/fabric-data-agent-sdk-validator.png":::

To explore a full working example, see the [sample notebook to validate example queries](https://aka.ms/fabric-data-agent-example-query-validator).

## Detect conflicts between example queries

After quality validation finishes, the Evaluation SDK automatically performs **conflict detection** on the approved example queries or few-shot examples. Conflict detection identifies inconsistencies that might cause the Data Agent to produce unpredictable or incorrect results.

A conflict is detected when two or more examples:

- Represent the **same intent** (based on a normalized version of the natural language question) but reference **different tables or views**.
- Compute the **same metric** by using **different aggregation logic** or **different levels of granularity**.
- Generate SQL queries that return **materially different results** for the same business question.

These conflicts indicate ambiguity or inconsistency within provided few-shot examples. Resolving them helps improve query determinism, accuracy, and overall agent behavior.

### Review conflict details

When the SDK detects conflicts, it expands each conflict into per-example rows. It provides detailed diagnostics, including:

- The examples involved in the conflict.
- The natural language question and corresponding SQL for each example.
- A description of the conflict that explains how the examples diverge.
- A confidence score that shows how reliable the conflict detection is.

Use this detailed view to understand which examples are in conflict and why. Use it to decide which examples to update or remove.

```python
# Display conflict summary
print(f"\nConflicts Detected: {result.conflict_count}")
print("Confidence Ratings: 5=High, 4=Medium, 3=Low, 2=Very Low, 1=Speculative\n")

# Access detailed conflict information as a pre-computed DataFrame
if result.conflict_count > 0:
    conflict_details_df = result.conflict_details
    display(conflict_details_df)
else:
    print("No conflict details to display.")
```

The following example shows the conflict detection output, the associated questions and SQL, and the confidence level of each detected conflict.

:::image type="content" source="media/how-to-evaluate-data-agent/evaluation-conflict-detection.png" alt-text="Screenshot of conflict detection results showing conflicting example queries and confidence levels." lightbox="media/how-to-evaluate-data-agent/evaluation-conflict-detection.png":::

## Understand validator scores

When you run the validator on your example queries, it generates three key scores for each example: **Clarity**, **Relatedness**, and **Mapping**. These scores come from how well your natural language questions and SQL queries align with best practices.

### Clarity

Clarity measures whether the natural language question is **clear and unambiguous**. Questions should be specific, include necessary metrics, timeframes, and filters, and avoid vague or multi-intent phrasing.

- Good example: "Total revenue by region for 2024."
- Example that needs improvement: "Show performance."

### Relatedness

Relatedness evaluates how closely the SQL query matches the **intent of the natural language question**. The SQL should return the correct metric, apply the proper filters, and match the requested granularity.

- Good example: A question asks for **count of customers in March 2025**, and SQL counts customers with `WHERE month='2025-03'`.
- Example that needs improvement: A question asks for **count**, but the SQL returns **SUM(revenue)** or filters a different period.

### Mapping

Mapping checks whether **all literals in the natural language question appear in the SQL query**. Every number, date, or category mentioned in the question should be explicitly represented in the SQL.

- Good example: "Orders over 100 in March 2025 for 'West'" corresponds to SQL that includes `> 100`, `2025-03`, and `'West'`.
- Example that needs improvement: SQL is missing one of those literals (for example, no month filter).

### Use the scores to improve examples

An example is considered **high quality** only if **all three scores**—Clarity, Relatedness, and Mapping—are positive. Use these scores to refine your example queries: rewrite unclear questions, align SQL more closely with the question intent, and ensure every literal in the question appears in the SQL query. This iterative process helps the Data Agent learn from better patterns and produce more accurate results.

## Related content

- [Example queries](data-agent-example-queries.md)
- [Fabric data agent Python SDK](fabric-data-agent-sdk.md)
- [Sample notebook to validate example queries](https://aka.ms/fabric-data-agent-example-query-validator)
