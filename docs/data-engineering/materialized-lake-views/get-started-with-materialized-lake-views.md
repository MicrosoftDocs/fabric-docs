---
title: Get Started with Materialized Lake Views in a Microsoft Fabric Lakehouse
description: Learn how to create your first materialized lake view in a Microsoft Fabric Lakehouse.
ms.topic: quickstart
ms.reviewer: bsankaran, sairamyeturi, nijelsf, hgowrisankar
ms.date: 12/03/2026
ai-usage: ai-assisted
#customer intent: As a data engineer, I want to create materialized lake views in a Microsoft Fabric Lakehouse so that I can optimize query performance and manage data quality.
---

# Get started with materialized lake views

In this quickstart, you create source tables in a lakehouse in Microsoft Fabric, define materialized lake views to transform raw data through progressive stages, and set up refresh schedules. By the end, you have a fully working bronze-to-gold pipeline with dependency-aware orchestration and lineage tracking.

## Prerequisites

* A [workspace](../../fundamentals/create-workspaces.md) with a Fabric-enabled
  [capacity](../../enterprise/licenses.md#capacity) and Contributor or higher access.
* A Lakehouse with [Lakehouse schemas](../Lakehouse-schemas.md) enabled.

## Create your first materialized lake view

1. Go to the [Fabric portal](https://app.fabric.microsoft.com/) and navigate to your workspace.

1. Open your Lakehouse and select **Materialized lake views**.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/manage-materialized-lake-views.png" alt-text="Screenshot that shows the menu item for managing materialized lake views." border="true" lightbox="./media/get-started-with-materialized-lake-views/manage-materialized-lake-views.png":::

1. Select **New** > **New notebook** > **Create with Spark SQL**. Alternatively, you can select **Open notebook** from the main canvas. 

   :::image type="content" source="./media/get-started-with-materialized-lake-views/new-materialized-lake-view.png" alt-text="Screenshot of selections for opening a new notebook to create a materialized lake view." border="true" lightbox="./media/get-started-with-materialized-lake-views/new-materialized-lake-view.png":::

   A new notebook opens with a template to create a materialized lake view.

1. Create the source tables `products` and `orders`. Enter the following SQL command into the existing notebook cell and run it:

   ```sql
   CREATE SCHEMA IF NOT EXISTS bronze;

   CREATE TABLE IF NOT EXISTS bronze.products (
      product_id INT,
      product_name STRING,
      price DOUBLE
   );

   INSERT INTO bronze.products VALUES
   (101, 'Laptop', 1200.50),
   (102, 'Smartphone', 699.99),
   (103, 'Tablet', 450.00);

   CREATE TABLE IF NOT EXISTS bronze.orders (
      order_id INT,
      product_id INT,
      quantity INT,
      order_date DATE
      );

   INSERT INTO bronze.orders VALUES
      (1001, 101, 2, '2025-06-01'),
      (1002, 103, 1, '2025-06-02'),
      (1003, 102, 3, '2025-06-03');
   ```

1. Refresh the  explorer to view the newly created `products` and `orders` tables under the `bronze` schema. Select **+ Code** to add a new cell below the existing one.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/source-tables-created.png" alt-text="Screenshot that shows source tables created in a Lakehouse." border="true" lightbox="./media/get-started-with-materialized-lake-views/source-tables-created.png":::

1. Enable change data feed (CDF) on the source tables so that [optimal refresh can use incremental processing](./refresh-materialized-lake-view.md). Copy the following SQL command into the new cell and run it:

   ```sql
   ALTER TABLE bronze.products SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
   ALTER TABLE bronze.orders SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
   ```

   Select **+ Code** to add another new cell.

1. Create the silver and gold materialized lake views:

   * `silver.cleaned_order_data` joins the bronze orders and products tables and calculates revenue for each order.
   * `gold.product_sales_summary` summarizes the silver data by product.

   Copy the following SQL into the new cell in the notebook you opened earlier. Run the cell to create the MLVs.

   ```sql
   CREATE SCHEMA IF NOT EXISTS silver;

   CREATE MATERIALIZED LAKE VIEW IF NOT EXISTS silver.cleaned_order_data AS
   SELECT 
      o.order_id,
      o.order_date,
      o.product_id,
      p.product_name,
      o.quantity,
      p.price,
      o.quantity * p.price AS revenue
   FROM bronze.orders o
   JOIN bronze.products p
   ON o.product_id = p.product_id;

   CREATE SCHEMA IF NOT EXISTS gold;

   CREATE MATERIALIZED LAKE VIEW IF NOT EXISTS gold.product_sales_summary AS
   SELECT
      product_id,
      product_name,
      SUM(quantity) AS total_quantity_sold,
      SUM(revenue) AS total_revenue,
      ROUND(AVG(revenue), 2) AS average_order_value
   FROM
      silver.cleaned_order_data
   GROUP BY
      product_id,
      product_name;
   ```

1. Refresh the Lakehouse explorer to view the newly created materialized lake views `cleaned_order_data` and `product_sales_summary` under the `silver` and `gold` schemas, respectively.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/materialized-lake-views-created.png" alt-text="Screenshot that shows materialized lake views created in a Lakehouse." border="true" lightbox="./media/get-started-with-materialized-lake-views/materialized-lake-views-created.png":::

1. You can further verify the results by querying the gold materialized lake view. Copy the following SQL command into a new cell and run it:

   ```sql
   SELECT * FROM gold.product_sales_summary;
   ```

   The output shows three rows — one for each product — with the total quantity sold, total revenue, and average order value calculated from the source orders data.

1. Close the notebook and go back to your Lakehouse. Select **Materialized lake views** and select **Manage**. You might need to select the refresh icon to view the autogenerated lineage.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/sample-lineage.png" alt-text="Screenshot that shows bronze orders and products flowing through the silver and gold materialized lake views." border="true" lightbox="./media/get-started-with-materialized-lake-views/sample-lineage.png":::
  
1. Schedule the lineage execution. Select **Manage schedules** from the ribbon. In the **Manage schedules** pane, select the **New schedule** button to create a schedule. Turn the radio button for **Schedule refresh** to **On** state. 

   :::image type="content" source="./media/get-started-with-materialized-lake-views/schedule-lineage-run.png" alt-text="Screenshot of the Create new schedule pane with Schedule refresh turned on for the quickstart lineage." border="true" lightbox="./media/get-started-with-materialized-lake-views/schedule-lineage-run.png":::

1. Select the materialized views to be refreshed, choose the desired **Refresh type**, configure the settings to be used for refresh and save it.

1. When the schedule runs at the time you chose, go to **Recent run(s)** to view the run and monitor its progress.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/ongoing-run-progress.png" alt-text="Screenshot of Recent runs showing the quickstart scheduled run in progress." border="true" lightbox="./media/get-started-with-materialized-lake-views/ongoing-run-progress.png":::

1. When the run finishes, the lineage status updates. Select the completed run to view the run details.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/completed-lineage-run.png" alt-text="Screenshot of a completed quickstart run with successful silver and gold materialized lake view refreshes and run details." border="true" lightbox="./media/get-started-with-materialized-lake-views/completed-lineage-run.png":::

1. Select **Analytics** to review run trends, success rates, and refresh durations. Select **Insights** to review any available insights for your materialized lake view runs.

   :::image type="content" source="./media/get-started-with-materialized-lake-views/run-analytics.png" alt-text="Screenshot of the Analytics page showing total runs, success rate, average duration, failed runs, and the run trend." border="true" lightbox="./media/get-started-with-materialized-lake-views/run-analytics.png":::

## What happens next

Now that you have a scheduled lineage refresh, Fabric automatically keeps your materialized lake views up to date as source data changes. When new rows are inserted into the `bronze.orders` or `bronze.products` tables, the next scheduled run detects the changes, refreshes the `silver.cleaned_order_data` view first (because the gold view depends on it), and then refreshes `gold.product_sales_summary` with the updated totals. You don't need to manage refresh order or write orchestration logic — Fabric handles it based on the lineage graph.

To learn more about refresh behavior and how Fabric determines the optimal strategy (incremental, full, or skip), see [Optimal refresh for materialized lake views in a Lakehouse](./refresh-materialized-lake-view.md). For a complete end-to-end walkthrough that demonstrates these concepts with a larger dataset, see [Tutorial: Implement medallion architecture with materialized lake views](./tutorial.md).

## Related content

* [What are materialized lake views in Fabric?](./overview-materialized-lake-view.md)
* [Spark SQL reference for materialized lake views](./create-materialized-lake-view.md)
* [Optimal refresh for materialized lake views](./refresh-materialized-lake-view.md)

## Create the MLVs with an agent

To create and run the complete example in a new notebook and schedule refreshes with an agent by using [Skills for Fabric](../../fundamentals/skills-for-fabric-install.md), use the following prompt. Replace the placeholders with your workspace, lakehouse, and new notebook names.

```copilot
Use Skills for Fabric. In workspace <workspace-name>, create a new notebook
named <notebook-name> and attach it to the schema-enabled lakehouse
<lakehouse-name>.

Generate the notebook code to create two tables, bronze.orders and
bronze.products, with a few sample rows in each. Enable change data feed
on both tables.

Create two materialized lake views: silver.cleaned_order_data to clean
and join the orders and products, and gold.product_sales_summary to
summarize quantity sold, revenue, and average order value by product.

Run the notebook and verify the results. Schedule refreshes for both MLVs
every 30 minutes.

Report the notebook link, validation results, and refresh schedule details.
```
