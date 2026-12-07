---
title: Process events using a SQL operator
description: Learn how to use a SQL operator to process events that flow through eventstreams.
ms.reviewer: arindamc
ms.topic: how-to
ms.date: 12/05/2026
ms.search.form: Event Processor
ai-usage: ai-assisted
---

# Use a SQL operator to process streaming events

With a SQL operator, you can filter, transform, aggregate, and route streaming data to multiple
outputs in Microsoft Fabric eventstreams. Queries use the Azure Stream Analytics (ASA)
query language, including its support for time-window calculations.

This article focuses on the SQL editor experience: inspect input schemas, define outputs,
write and test queries, and publish the transformation.

## Prerequisites

- You need access to a workspace in the Fabric capacity license mode or the trial license
  mode with Contributor or higher permissions.
- Use an eventstream with a configured source and incoming events to query and test. To get
  started, [create an eventstream](./create-manage-an-eventstream.md) and [add a source](./add-manage-eventstream-sources.md).

The walkthrough uses the sample stock-market events. Substitute your own input and output names;
the multiple-output example requires an input field named `symbol`.

## Limitations

Before you add a SQL operator:

- Eventstream names that include an underscore (_) or dot (.) aren't compatible with SQL
  operators. Create an eventstream without underscores or dots in its name.
- Don't combine a SQL operator with built-in operators in the same processing path.
  Chaining multiple SQL operators in one path isn't supported.
- Create new destination nodes for the SQL operator. Existing destination nodes can't be
  reused.

## Add a SQL operator to an eventstream

Follow these steps to configure a query and publish its results to a destination.

1. Open your eventstream in **Edit** mode. Select **Transform events** on the ribbon.
   Alternatively, select **+** next to the stream node on the canvas, and then select
   **Transform events**.

    :::image type="content" source="./media/process-events-using-sql-code-editor/transform-sql-menu.png" alt-text="Screenshot of the canvas with the plus button and Transform events menu option highlighted." lightbox="./media/process-events-using-sql-code-editor/transform-sql-menu.png":::

1. In the **Transform events** pane, under **Custom code operators**, select **Configure**
   on the **SQL code** card.

    :::image type="content" source="./media/process-events-using-sql-code-editor/transform-sql-inline.png" alt-text="Screenshot of the SQL code card with Configure highlighted." lightbox="./media/process-events-using-sql-code-editor/transform-sql-inline.png":::

1. On the **SQL code** pane, enter a unique **Operation name**, such as `StockMarketQuery`.
   Select **Edit query** to open the full-screen SQL editor.

    :::image type="content" source="./media/process-events-using-sql-code-editor/operation-name-edit-query.png" alt-text="Screenshot of the Operation name field and Edit query button highlighted." lightbox="./media/process-events-using-sql-code-editor/operation-name-edit-query.png":::

1. Inspect your input in the **Query data** pane.

    :::image type="content" source="./media/process-events-using-sql-code-editor/sql-full-editor.png" alt-text="Screenshot of the initial SQL editor with Schematized events and Classified events highlighted in Query data." lightbox="./media/process-events-using-sql-code-editor/sql-full-editor.png":::

    Expand the input to view its schema information:

    - Under **Schematized events**, expand an entry to view schema content retrieved from
      the schemas registered in the schema set.
    - Under **Classified events**, entries appear only after you
      [identify and save a classifier](./process-events-with-classifier.md#classify-events)
      for your input stream. Expand an entry to view schema information inferred from
      the events currently present in the eventstream.

    For example, expanding a classified stock event shows inferred fields such as `time`,
    `symbol`, and `bidPrice`.

    :::image type="content" source="./media/process-events-using-sql-code-editor/classified-events-schema.png" alt-text="Screenshot of an expanded classified stock event showing inferred fields and type icons." lightbox="./media/process-events-using-sql-code-editor/classified-events-schema.png":::

1. In **Outputs**, select **+** and choose an output type. This walkthrough uses
   **Eventhouse**. The menu also includes **Activator**, **Business events**, **Lakehouse**,
   and **Stream**.

    :::image type="content" source="./media/process-events-using-sql-code-editor/select-destination.png" alt-text="Screenshot of the add-output menu with the plus button and Eventhouse option highlighted." lightbox="./media/process-events-using-sql-code-editor/select-destination.png":::

    Select the output name to enter an alias, such as `StocksPriceEventhouseDest`. Use
    this alias in the query's `INTO` clause.

    :::image type="content" source="./media/process-events-using-sql-code-editor/output-alias.png" alt-text="Screenshot of the named StocksPriceEventhouseDest output highlighted in the Outputs list." lightbox="./media/process-events-using-sql-code-editor/output-alias.png":::

1. Replace the initial query's `[OUTPUT]` placeholder with your output alias. Use the
   names in **Query data** and fields that exist in your input.

    For supported query syntax, see the
    [Azure Stream Analytics and Eventstream query language reference](/stream-analytics-query/stream-analytics-query-language-reference).

    Here's the basic query structure:

    ```sql
    SELECT column1, column2, ...
    INTO [output alias]
    FROM [input alias]
    ```

    Start with this pass-through query to send all input fields to the eventhouse output.
    The names match the stock-market walkthrough:

    ```sql
    SELECT * INTO [StocksPriceEventhouseDest] FROM [StockMarketES-stream]
    ```

    For other transformation patterns, see [Query examples](#query-examples).

1. Select **Test query** on the ribbon. On the **Test result** tab, check that the results
   match your transformation logic.

    :::image type="content" source="./media/process-events-using-sql-code-editor/test-results.png" alt-text="Screenshot of the valid stock-market query and populated results, with Test query and Test result highlighted." lightbox="./media/process-events-using-sql-code-editor/test-results.png":::

1. Select **Save** on the ribbon to save the query and exit the SQL editor. On the
   **SQL code** pane, select **Save** if the button is enabled.

    > [!NOTE]
    > Saving the query doesn't publish your eventstream changes. Changes made in **Edit**
    > mode go live after you publish the eventstream.

1. Configure the destination node. For destination-specific settings, see
   [Add and manage a destination in an eventstream](./add-manage-eventstream-destinations.md).

1. Select **Publish** to apply the changes.

    :::image type="content" source="./media/process-events-using-sql-code-editor/complete.png" alt-text="Screenshot of the single-output eventstream in Edit mode with Publish highlighted." lightbox="./media/process-events-using-sql-code-editor/complete.png":::

    In **Live** view, check the topology and data preview. For more information, see
    [Edit and publish an eventstream](./edit-publish.md).

    :::image type="content" source="./media/process-events-using-sql-code-editor/published-live-view.png" alt-text="Screenshot of the published single-output topology and populated data preview, with Live highlighted." lightbox="./media/process-events-using-sql-code-editor/published-live-view.png":::

## Generate and reuse common table expressions

The SQL editor can generate a common table expression (CTE) that filters the input to
a classified event type.

Generating a CTE from a classified event requires a
[schema-aware eventstream (Preview)](./create-schema-aware-eventstream.md).

This example starts with the single-output pass-through query from the walkthrough,
before adding any CTEs. First,
[identify and save a classifier](./process-events-with-classifier.md#classify-events)
for your input so that the event type you want appears under **Classified events**.

1. In the query editor, place the cursor before the `SELECT ... INTO` statement.

1. In **Query data**, expand **Classified events** under your input. Hover over the event
   type you want, such as `NSFT`, and select **Insert code snippet** (the arrow icon).

    :::image type="content" source="./media/process-events-using-sql-code-editor/insert-classified-event-common-table-expression.png" alt-text="Screenshot of the NSFT classified event with the Insert code snippet arrow highlighted and its tooltip visible." lightbox="./media/process-events-using-sql-code-editor/insert-classified-event-common-table-expression.png":::

1. Review the generated `WITH` clause. For `NSFT`, the editor creates `NSFTEvents`, which
   selects input events whose `symbol` is `NSFT`. In this example, the existing output
   statement still reads from the full input stream.

    :::image type="content" source="./media/process-events-using-sql-code-editor/generated-classified-event-common-table-expression.png" alt-text="Screenshot of the generated NSFTEvents CTE highlighted above the existing output query." lightbox="./media/process-events-using-sql-code-editor/generated-classified-event-common-table-expression.png":::

1. Change the output statement to read from the generated CTE: use `FROM [NSFTEvents]`
   to process only the `NSFT` events. Then
   [test, save, and publish the query](#add-a-sql-operator-to-an-eventstream).

You can also define CTEs manually with a
[WITH clause](/stream-analytics-query/with-azure-stream-analytics) to reuse intermediate
logic. In the following example, both output statements reference the named result
`InputStream`.

```sql
-- Named result reused by both outputs
WITH InputStream AS (
    SELECT *
    FROM [SQLDemoES-stream]
)

-- Query 1: Archive all data to a lakehouse
SELECT *
INTO [RawArchive]
FROM [InputStream]

-- Query 2: Aggregate and filter data for an eventhouse
SELECT System.Timestamp() AS EventTime, COUNT(*) AS EventCount
INTO [AggregationResults]
FROM [InputStream]
GROUP BY TumblingWindow(minute, 1)
HAVING COUNT(*) > 100
```

## Write to multiple destinations from a single SQL operator

To send results to multiple destinations, define an output for each destination and use
multiple `SELECT ... INTO` statements in one query.

All outputs from the same query share the same activation status, data insights, and
runtime logs.

1. Select the SQL operator node. On the **SQL code** pane, select **Edit query**.

1. In **Outputs**, select **+** and choose the output type. Select the new output's name to
   enter an alias. Repeat for each additional destination.

    For this example, keep the **Eventhouse** output named `StocksPriceEventhouseDest`
    and add a **Stream** output named `NSFTPriceFeed`.

1. Enter a query with a `SELECT ... INTO` statement for each output. Replace the input
   and output aliases with your own names.

    The following query filters events whose `symbol` is `NSFT` into `NSFTPriceFeed`,
    while sending all events to `StocksPriceEventhouseDest`. The `WITH` clause names
    the filtered result `NSFTEvents`. You can
    [generate this CTE from a classified event](#generate-and-reuse-common-table-expressions)
    instead of writing the filter yourself.

    ```sql
    WITH NSFTEvents AS (
        SELECT *
        FROM [StockMarketES-stream]
        WHERE [StockMarketES-stream].[symbol] = 'NSFT'
    )
    SELECT * INTO [NSFTPriceFeed] FROM [NSFTEvents]
    SELECT * INTO [StocksPriceEventhouseDest] FROM [StockMarketES-stream]
    ```

1. Select **Test query**. On the **Test result** tab, use the output selector to check each
   output's results.

    :::image type="content" source="./media/process-events-using-sql-code-editor/add-multiple-destination-query.png" alt-text="Screenshot of the valid two-output stock-market query and filtered results, with the Test result output selector highlighted." lightbox="./media/process-events-using-sql-code-editor/add-multiple-destination-query.png":::

1. Save the query, configure the destinations, and publish the eventstream as described in
   [Add a SQL operator to an eventstream](#add-a-sql-operator-to-an-eventstream).

    The following example shows a SQL operator connected to two output destinations.

    :::image type="content" source="./media/process-events-using-sql-code-editor/multiple-destinations-sql-operator.png" alt-text="Screenshot of the published SQL operator branching to NSFTPriceFeed and the eventhouse destination." lightbox="./media/process-events-using-sql-code-editor/multiple-destinations-sql-operator.png":::

## Use event time

By default, eventstreams process events by arrival time. To use event time, also
called application time, specify `TIMESTAMP BY` in your query.

For an input event with an `eventTime` field:

```json
{
    "deviceId": "device123",
    "temperature": 72,
    "eventTime": "2024-01-01T12:00:00Z"
}
```

Use the following query to assign that field as the event timestamp. Replace `Input` and
`Output` with your aliases.

```sql
SELECT
    deviceId,
    temperature,
    System.Timestamp() AS EventTimestamp
INTO
    [Output]
FROM
    [Input]
TIMESTAMP BY eventTime;
```

You can also set thresholds for late-arriving and out-of-order events in the SQL
operator's advanced settings.

:::image type="content" source="./media/process-events-using-sql-code-editor/advanced-settings.png" alt-text="Screenshot of SQL operator advanced settings for late-arriving and out-of-order events." lightbox="./media/process-events-using-sql-code-editor/advanced-settings.png":::

## Query examples

The following examples show other transformation patterns. Replace input and output
aliases with your own names, keep the square brackets, and use fields that exist in your
input.

### Process temperature readings

Use `TumblingWindow` to calculate each room's average temperature in one-minute windows.
This example returns rooms whose average temperature exceeds 75. The input must contain
`roomId` and `temperature` fields.

```sql
SELECT
    System.Timestamp() AS WindowEnd,
    roomId,
    AVG(temperature) AS AvgTemp
INTO
    [output]
FROM
    [input]
GROUP BY
    roomId,
    TumblingWindow(minute, 1)
HAVING
    AVG(temperature) > 75
```

Use a `CASE` expression to categorize each temperature as high, normal, or low.

```sql
SELECT
    deviceId,
    temperature,
    CASE
        WHEN temperature > 85 THEN 'High'
        WHEN temperature BETWEEN 60 AND 85 THEN 'Normal'
        ELSE 'Low'
    END AS TempCategory
INTO
    [CategorizedTempOutput]
FROM
    [SensorInput]
```

### Aggregate city sales

Use `TumblingWindow` to compute fixed, nonoverlapping one-minute sales totals by city.

```sql
SELECT
    System.Timestamp() AS WindowEnd,
    city,
    SUM(salesAmount) AS TotalSales
INTO
    [output]
FROM
    [input]
GROUP BY
    city,
    TumblingWindow(minute, 1)
```

### Detect order bursts

Use `HoppingWindow` to identify users who place more than 10 orders within a five-minute
rolling window, evaluated every minute. This pattern can help detect bursts or potential
bot activity.

```sql
SELECT
    System.Timestamp() AS WindowEnd,
    userId,
    COUNT(*) AS OrderCount
INTO
    [output]
FROM
    [input]
GROUP BY
    userId,
    HoppingWindow(minute, 5, 1)
HAVING
    COUNT(*) > 10
```

### Flag potential anomalies

Use `HoppingWindow` to compute a rolling average and flag devices whose maximum metric
value exceeds twice the average in a 10-minute window.

```sql
SELECT
    System.Timestamp() AS WindowEnd,
    deviceId,
    AVG(metricValue) AS RollingAvg,
    MAX(metricValue) AS CurrentMax
INTO
    [output]
FROM
    [input]
GROUP BY
    deviceId,
    HoppingWindow(minute, 10, 1)
HAVING
    MAX(metricValue) > 2 * AVG(metricValue)
```

## Related content

- [Add and manage a destination in an eventstream](./add-manage-eventstream-destinations.md)
- [Edit and publish an eventstream](./edit-publish.md)
- [Azure Stream Analytics and Eventstream query language reference](/stream-analytics-query/stream-analytics-query-language-reference)

