---
title: Best practices for incremental refresh in materialized lake views
description: Learn how to enable efficient change processing, handle deletes, and structure materialized lake views for incremental refresh in Microsoft Fabric.
ms.topic: best-practice
ms.date: 12/12/2026
ai-usage: ai-assisted
# customer intent: As a data engineer, I want to follow incremental refresh best practices so that my materialized lake views process source changes efficiently.
---

# Best practices for incremental refresh in materialized lake views

Incremental refresh processes changes to source data instead of recomputing an entire materialized lake view (MLV). For an introduction, see [Optimal refresh for materialized lake views](./refresh-materialized-lake-view.md). Incremental refresh is an evolving feature. Refer to the latest documentation and [supported SQL clauses and constructs](./refresh-materialized-lake-view.md#sql-constructs-supported-by-incremental-refresh) for current capabilities.

This article describes good practices and the steps to enable incremental refresh for materialized lake views. Complete the steps in order:

1. [Enable Change Data Feed](#step-1-enable-change-data-feed) on every source Delta table and intermediate MLV consumed by another MLV.
1. [Handle deletes](#step-2-handle-deletes) with deletion vectors and a refresh hint.
1. [Use supported alternatives](#step-3-use-supported-alternatives-for-incremental-refresh) for constructs that prevent incremental refresh.
1. [Split complex logic](#step-4-prefer-simple-mlvs-over-a-single-complex-mlv) into simple MLVs.

## Step 1: Enable Change Data Feed

Enable Change Data Feed (CDF) **on every source Delta table or MLV referenced by the MLV definition**, including intermediate MLVs consumed by later stages. CDF captures inserts, updates, and deletes so Fabric can identify the rows that changed between refreshes.

### Enable CDF

Set the following table property when you create a source table or intermediate MLV:

```text
delta.enableChangeDataFeed = true
```

For an existing source Delta table, use `ALTER TABLE`:

```sql
ALTER TABLE bronze.order_lines
SET TBLPROPERTIES ('delta.enableChangeDataFeed' = true);
```

For MLVs, include the property in the `TBLPROPERTIES` clause of the creation statement. To change an existing MLV, first retrieve its complete definition, then follow [Update a materialized lake view](./create-materialized-lake-view.md#update-a-materialized-lake-view). Change only the CDF property, preserving the existing query, constraints, partitioning, refresh hints, and all other properties.

> [!NOTE]
> CDF is required for incremental refresh, including insert-only workloads. Without CDF, optimal refresh can only choose between no refresh and full refresh. For details, see [Enable incremental refresh](./refresh-materialized-lake-view.md#enable-incremental-refresh).

## Step 2: Handle deletes

When source data contains deletes, the refresh engine needs to identify the affected rows in the materialized result. Enable deletion-vector support and declare a refresh hint on the MLV to identify those rows.

### Enable deletion vectors

[Deletion vectors (DVs)](../delta-lake-deletion-vectors.md) represent deleted rows without immediately rewriting their data files.

Before creating an MLV with a refresh hint, you must set the following configuration as a Spark property in Fabric. This setting enables automatic deletion-vector creation and is required even if you explicitly set the output table property:

```text
spark.materialized.lake.views.dv.auto.create.enabled = true
```

With automatic deletion-vector creation enabled, you don't need to specify the output table property explicitly. You can optionally set `delta.enableDeletionVectors = true` in the `TBLPROPERTIES` clause when you create the MLV. The following example includes this optional property and a refresh hint, as described in the next section:

```sql
CREATE MATERIALIZED LAKE VIEW gold.order_items
(
    REFRESH_HINT order_line_key UNIQUE (order_id, line_id)
)
TBLPROPERTIES ('delta.enableDeletionVectors' = true)
AS
SELECT order_id, line_id, quantity
FROM bronze.order_lines;
```

Don't replace an already-configured MLV solely to add this optional property. If you need to change an existing MLV's properties, first retrieve its complete definition, then follow [Update a materialized lake view](./create-materialized-lake-view.md#update-a-materialized-lake-view). Preserve its existing query, constraints, partitioning, refresh hints, and other properties.

### Add a refresh hint to the MLV

Use a [refresh hint](./optimal-refresh-handling-deletes-updates.md#define-a-refresh-hint) to declare the column or columns that uniquely identify each output row.

```sql
REFRESH_HINT order_line_key UNIQUE (order_id, line_id)
```

Choose keys at the **MLV output grain**. For example, an order-line result typically needs both `order_id` and `line_id`, rather than `order_id` alone.

Before creating the hint, check the candidate output for duplicate keys and `NULL` values. For an existing `gold.order_items` MLV, the following duplicate-key query must return **no rows**:

```sql
SELECT order_id, line_id, COUNT(*) AS row_count
FROM gold.order_items
GROUP BY order_id, line_id
HAVING COUNT(*) > 1;
```

The following `NULL`-key check always returns one row. The value of `null_keys` must be **0**, not an empty result:

```sql
SELECT COUNT(*) AS null_keys
FROM gold.order_items
WHERE order_id IS NULL OR line_id IS NULL;
```

If either check fails, correct the key or source data before declaring the hint. For a new MLV, run these checks against the output of its defining query. Recheck both conditions whenever the view definition or upstream data changes.

> [!IMPORTANT]
> Fabric trusts the declared uniqueness; it doesn't validate it at runtime. The specified columns must identify output rows uniquely and contain no `NULL` values.

> [!NOTE]
> If the percentage of deleted rows exceeds a threshold determined by the refresh algorithm's cost analysis, Fabric falls back to a full refresh to avoid a longer incremental refresh.

## Step 3: Use supported alternatives for incremental refresh

If a construct prevents incremental refresh, rewrite it as an equivalent supported pattern that preserves the business result. For the full list, see [SQL constructs supported by incremental refresh](./refresh-materialized-lake-view.md#sql-constructs-supported-by-incremental-refresh).

The following table shows sample rewrites. If your query still doesn't refresh incrementally after these steps, use [skills for Fabric](../../fundamentals/skills-for-fabric-install.md) to check whether the query is supported for incremental refresh and, if it isn't, to rewrite it.

| Pattern | Alternative | Sample |
|---|---|---|
| Window functions (ranking, latest row) | Keep the MLV simple. Compute the rank in the consuming query, then filter it in an outer query. Preserve tie-breaking. | See [Apply ranking in a consuming query](#apply-ranking-in-a-consuming-query). |
| `current_timestamp()`, moving-time filters | Materialize stable event dates; filter relative time in the consuming query. | MLV: `event_date`<br>Query: `WHERE event_date >= date_sub(current_date(), 7)` |
| `WHERE id IN (SELECT id FROM keys)` | Use a `LEFT SEMI JOIN` to preserve input-row multiplicity even when the keys contain duplicates. Incremental refresh requires the right-side input to remain unchanged during the refresh cycle. Don't apply this rewrite to `NOT IN` or scalar subqueries. | `SELECT f.* FROM facts AS f LEFT SEMI JOIN keys AS k ON f.id = k.id` |
| Enrichment with changing lookup inputs | Isolate it in a focused MLV. Keep the outer join unless dropping unmatched rows is intended. Changes to the right-side lookup still force a full refresh of the enrichment MLV; separating stages isolates that recomputation. | MLV 1: `cleaned facts`<br>MLV 2: `facts LEFT JOIN lookup` |

### Apply ranking in a consuming query

Keep the cleaned rows in an MLV, then compute and filter the rank in the consuming query rather than in the MLV definition. The following example selects the latest order line per order, using `line_id` to break ties in `updated_at`:

```sql
WITH ranked AS (
    SELECT
        order_id,
        line_id,
        quantity,
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY updated_at DESC, line_id DESC
        ) AS row_rank
    FROM silver.cleaned_order_lines
)
SELECT order_id, line_id, quantity
FROM ranked
WHERE row_rank = 1;
```

## Step 4: Prefer simple MLVs over a single complex MLV

Break a transformation into a small number of focused MLVs when it combines several responsibilities, such as cleansing, joining, and aggregation. Give each MLV a clear purpose and output grain.

The following table shows an example materialized lake view dependency chain, in processing order.

| Stage | Purpose |
|---|---|
| Source Delta tables | Provide raw business data. |
| Cleaned MLV | Apply types, deterministic filters, and data-quality rules. |
| Enriched MLV | Join data at a clearly defined business grain. |
| Aggregate MLV | Provide reusable business measures. |

Fabric tracks dependencies and refreshes MLVs in dependency order. Separate stages let you reuse intermediate results, locate expensive operations, and isolate logic that requires full recomputation.

Choose boundaries where a stage is reused, reduces the data substantially, or has a different change pattern. A common table expression (CTE) can improve readability, but it doesn't create a separately materialized stage.

## Related content

* [Optimal refresh for materialized lake views](./refresh-materialized-lake-view.md)
* [Enable optimal refresh for deletes and updates](./optimal-refresh-handling-deletes-updates.md)
