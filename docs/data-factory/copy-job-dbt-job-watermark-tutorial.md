---
title: "Tutorial: Copy and transform data incrementally with a watermark in Copy job and dbt job"
description: Use Copy job and dbt job in a Fabric pipeline to copy and transform only new and changed rows with a watermark, and reload to fix hard deletes.
ms.reviewer: meghasony
ms.service: fabric
ms.subservice: data-factory
ms.topic: tutorial
ms.date: 12/29/2026
ms.custom: dbt
ai-usage: ai-assisted
---

# Tutorial: Copy and transform data incrementally with a watermark in Copy job and dbt job

In this tutorial, you build a pipeline for Zava, a fictional retailer, that runs a Copy job and a dbt job. The Copy job uses a watermark column, `updated_at`, to copy only new and changed rows into bronze tables. The dbt job then merges only those rows into silver tables and rebuilds a gold table for reports.

A watermark works when every insert and update sets `updated_at`, and when deletes only flag a row instead of removing it (soft deletes). It can't detect rows removed from the source (hard deletes) or rows that arrive late with an older `updated_at`, so this tutorial shows how to reload a table to fix them. Incremental runs also skip rows where `updated_at` is NULL. If deletes must reach your reports on every run and your source supports [Change Data Capture (CDC) in Copy job](cdc-copy-job.md#supported-connectors), use CDC together with delete-aware silver transformations. To compare the two approaches, see [Incremental copy in Copy job](incremental-copy-job.md).

In this tutorial, you:

> [!div class="checklist"]
> - Create a Copy job and a dbt job that process only new and changed rows.
> - Run both jobs in one pipeline.
> - Recover from a failed model.
> - Fix hard deletes and late-arriving rows.

## Prerequisites

- A Fabric workspace with a capacity, where you have the Contributor role or higher.
- Basic familiarity with SQL and dbt models.

## Architecture

You use two warehouses. Zava_Source stands in for your operational database, and Zava_Analytics holds the bronze, silver, and gold layers.

| Layer | Warehouse and schema | Built by |
|---|---|---|
| Source | Zava_Source, `dbo` | Sample script |
| Bronze | Zava_Analytics, `bronze` | Copy job - Zava_Copy_to_Bronze |
| Silver | Zava_Analytics, `dbt_silver` | dbt job - Zava_dbt_Transform |
| Gold | Zava_Analytics, `dbt_gold` | dbt job - Zava_dbt_Transform |

In the [medallion architecture](../onelake/onelake-medallion-lakehouse-architecture.md), bronze keeps rows as they arrive, silver cleans them, and gold shapes them for reports. In this tutorial, bronze keeps the latest version of each source row, not its history, so you can rebuild silver and gold without reading the source again.

Each job keeps track of what it already processed. The copy job copies only the source rows whose `updated_at` is newer than its watermark, and adds an [audit column](audit-columns-copy-job.md), `extracted_at`, with the time it extracted each row from the source. Each silver model then reads only the bronze rows whose `extracted_at` is newer than its own newest row, including rows that a reload copies again.

## Create the warehouses

1. In your workspace, select **+ New item** > **Warehouse**, enter **Zava_Source**, and select **Create**.

1. Select **New SQL query**, paste the following script, and select **Run**. It creates three tables with 10 customers, 6 products, and 20 orders.

   ```sql
   -- The scripts in this tutorial set updated_at on every insert and update, so Copy job can use it as the incremental column

   CREATE TABLE dbo.customers
   (
       customer_id   INT          NOT NULL,
       customer_name VARCHAR(100) NOT NULL,
       city          VARCHAR(50)  NOT NULL,
       loyalty_tier  VARCHAR(20)  NOT NULL,
       updated_at    DATETIME2(6) NOT NULL
   );

   CREATE TABLE dbo.products
   (
       product_id   INT            NOT NULL,
       product_name VARCHAR(100)   NOT NULL,
       category     VARCHAR(50)    NOT NULL,
       unit_price   DECIMAL(10, 2) NOT NULL,
       is_active    BIT            NOT NULL,
       updated_at   DATETIME2(6)   NOT NULL
   );

   CREATE TABLE dbo.orders
   (
       order_id     INT            NOT NULL,
       customer_id  INT            NOT NULL,
       product_id   INT            NOT NULL,
       order_date   DATE           NOT NULL,
       quantity     INT            NOT NULL,
       unit_price   DECIMAL(10, 2) NOT NULL,
       order_status VARCHAR(20)    NOT NULL,
       updated_at   DATETIME2(6)   NOT NULL
   );

   INSERT INTO dbo.customers (customer_id, customer_name, city, loyalty_tier, updated_at)
   VALUES
       (1,  'Alex Rivera',   'Seattle',   'Gold',   SYSUTCDATETIME()),
       (2,  'Sam Chen',      'London',    'Silver', SYSUTCDATETIME()),
       (3,  'Priya Nair',    'Bengaluru', 'Bronze', SYSUTCDATETIME()),
       (4,  'Jordan Smith',  'Sydney',    'Silver', SYSUTCDATETIME()),
       (5,  'Taylor Brooks', 'Toronto',   'Bronze', SYSUTCDATETIME()),
       (6,  'Morgan Diaz',   'Berlin',    'Gold',   SYSUTCDATETIME()),
       (7,  'Casey Ito',     'Tokyo',     'Bronze', SYSUTCDATETIME()),
       (8,  'Riley Walsh',   'Dublin',    'Silver', SYSUTCDATETIME()),
       (9,  'Jamie Tan',     'Singapore', 'Bronze', SYSUTCDATETIME()),
       (10, 'Drew Martin',   'Paris',     'Gold',   SYSUTCDATETIME());

   INSERT INTO dbo.products (product_id, product_name, category, unit_price, is_active, updated_at)
   VALUES
       (1, 'Cordless drill',   'Tools',    79.99, 1, SYSUTCDATETIME()),
       (2, 'Paint roller set', 'Paint',    14.50, 1, SYSUTCDATETIME()),
       (3, 'Garden hose 25 m', 'Garden',   29.00, 1, SYSUTCDATETIME()),
       (4, 'LED work light',   'Lighting', 39.95, 1, SYSUTCDATETIME()),
       (5, 'Tool box',         'Storage',  24.99, 1, SYSUTCDATETIME()),
       (6, 'Wood stain 1 L',   'Paint',    18.75, 1, SYSUTCDATETIME());

   INSERT INTO dbo.orders (order_id, customer_id, product_id, order_date, quantity, unit_price, order_status, updated_at)
   SELECT
       n.n,
       ((n.n - 1) % 10) + 1,
       p.product_id,
       DATEADD(DAY, -n.n, CAST(SYSUTCDATETIME() AS DATE)),
       (n.n % 3) + 1,
       p.unit_price,
       'Placed',
       SYSUTCDATETIME()
   FROM (VALUES (1), (2), (3), (4), (5), (6), (7), (8), (9), (10),
                (11), (12), (13), (14), (15), (16), (17), (18), (19), (20)) AS n(n)
   JOIN dbo.products AS p
       ON p.product_id = ((n.n - 1) % 6) + 1;
   ```

1. Create a warehouse named **Zava_Analytics**, and run the following script in it.

   ```sql
   -- Creates the schema where the Copy job lands the raw (bronze) tables.
   CREATE SCHEMA bronze;
   ```

## Create the Copy job

1. Select **+ New item** > **Copy job**, enter **Zava_Copy_to_Bronze**, and select **Create**.

1. On **Choose data source**, select **Zava_Source** on the **OneLake catalog** tab.

1. On **Choose data**, select **dbo.customers**, **dbo.orders**, and **dbo.products**. Then select each table in turn, and under **Audit columns**, select **+ New**. Enter **extracted_at** as the **Name**, and select **Data extraction time** as the **Value**.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/copy-job-audit-column.png" alt-text="Screenshot of the Choose data page with the audit column extracted_at set to Data extraction time.":::

1. On **Choose data destination**, select **Zava_Analytics**.

1. On **Settings**, make sure **Incremental copy** is selected, and set **Incremental column** to **updated_at** for each table.

1. Under **Write method**, make sure **Overwrite destination on full load** is selected. Select **Edit write method**, select **Merge (Preview)**, and set the key column for each table: **customer_id** for **dbo.customers**, **order_id** for **dbo.orders**, and **product_id** for **dbo.products**. Merge, which is in preview, updates rows that have the same key and inserts new ones, so bronze keeps one row per key.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/copy-job-settings.png" alt-text="Screenshot of the Settings page with Merge (Preview), Overwrite destination on full load, and updated_at as the incremental column.":::

1. On **Map to destination**, set the schema to **bronze** for each table. Then, for each table, select **Edit column mapping**, set the type of **extracted_at** to **varchar** (length **8000**), and select **Apply**. Copy job writes the extraction time as UTC text, such as `2026-12-14T08:57:53.8178784Z`, so mapping it to `datetime2` makes the copy fail. The silver models convert it to `datetime2` instead.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/copy-job-column-mapping.png" alt-text="Screenshot of the column mapping with extracted_at as varchar, length 8000.":::

1. On **Review + save**, select **Run once**, clear **Start data transfer immediately**, and select **Save**. The pipeline runs the Copy job, so you don't start it now.

## Create the dbt job

The dbt job builds the silver and gold layers. The silver models are incremental. The first run, or a run with **Full refresh**, builds them from all of bronze. Later runs read only the bronze rows whose `extracted_at` is newer than the model's newest row, and merge them by `unique_key`. The gold model is rebuilt on every run.

1. Select **+ New item** > **dbt job**, enter **Zava_dbt_Transform**, and select **Create**.

1. Select **Adapter settings**. On the **OneLake catalog** tab, select **Zava_Analytics**, set **Schema** to **dbt**, and select **Apply**.

1. For each file in the next steps, select **Add files** > **New file**, enter the folder (such as **models/silver**) and the file name, select the file type, and select **Create**. Replace the template text with the code, and then select **Save**. The first file you add also creates the default project, including `dbt_project.yml`.

1. In **models/silver**, add **sources.yml**, which points dbt to bronze, and **schema.yml**, which tests the keys.

   **sources.yml**

   ```yml
   version: 2

   sources:
     - name: bronze
       description: Raw tables that the Copy job lands from Zava_Source.
       schema: bronze
       tables:
         - name: customers
         - name: products
         - name: orders
   ```

   **schema.yml**

   ```yml
   version: 2

   models:
     - name: customers
       columns:
         - name: customer_id
           data_tests:
             - unique
             - not_null
     - name: products
       columns:
         - name: product_id
           data_tests:
             - unique
             - not_null
     - name: orders
       columns:
         - name: order_id
           data_tests:
             - unique
             - not_null
   ```

1. In **models/silver**, add **customers.sql**, **products.sql**, and **orders.sql**.

   **customers.sql**

   ```sql
   {{ config(unique_key='customer_id') }}

   select
       customer_id,
       trim(customer_name) as customer_name,
       trim(city) as city,
       loyalty_tier,
       updated_at,
       cast(extracted_at as datetime2(6)) as extracted_at
   from {{ source('bronze', 'customers') }}

   {% if is_incremental() %}
   -- Later runs: only rows that Copy job loaded after the newest row in this model
   where cast(extracted_at as datetime2(6)) > (select coalesce(max(extracted_at), '1900-01-01') from {{ this }})
   {% endif %}
   ```

   **products.sql**

   ```sql
   {{ config(unique_key='product_id') }}

   select
       product_id,
       trim(product_name) as product_name,
       category,
       unit_price,
       case when is_active = 1 then 'Active' else 'Discontinued' end as product_status,
       updated_at,
       cast(extracted_at as datetime2(6)) as extracted_at
   from {{ source('bronze', 'products') }}

   {% if is_incremental() %}
   -- Later runs: only rows that Copy job loaded after the newest row in this model
   where cast(extracted_at as datetime2(6)) > (select coalesce(max(extracted_at), '1900-01-01') from {{ this }})
   {% endif %}
   ```

   **orders.sql**

   ```sql
   {{ config(unique_key='order_id') }}

   select
       order_id,
       customer_id,
       product_id,
       order_date,
       quantity,
       unit_price,
       cast(quantity * unit_price as decimal(12, 2)) as order_amount,
       order_status,
       updated_at,
       cast(extracted_at as datetime2(6)) as extracted_at
   from {{ source('bronze', 'orders') }}

   {% if is_incremental() %}
   -- Later runs: only rows that Copy job loaded after the newest row in this model
   where cast(extracted_at as datetime2(6)) > (select coalesce(max(extracted_at), '1900-01-01') from {{ this }})
   {% endif %}
   ```

1. In **models/gold**, add **daily_sales.sql**, which sums sales per day and product category.

   ```sql
   select
       o.order_date,
       p.category,
       count(*) as orders,
       sum(o.quantity) as units,
       sum(o.order_amount) as revenue
   from {{ ref('orders') }} as o
   join {{ ref('products') }} as p
       on p.product_id = o.product_id
   where o.order_status <> 'Cancelled'
   group by o.order_date, p.category
   ```

1. Update the `models` section of **dbt_project.yml** so the file matches the following. Because the target schema is `dbt`, the dbt job creates these models in the `dbt_silver` and `dbt_gold` schemas.

   ```yml
   name: 'my_dbt_project'
   version: '1.0.0'
   config-version: 2

   profile: 'default'

   model-paths: ["models"]
   seed-paths: ["seeds"]
   snapshot-paths: ["snapshots"]
   analysis-paths: ["analyses"]
   macro-paths: ["macros"]
   test-paths: ["tests"]
   docs-paths: ["docs"]
   asset-paths: ["assets"]

   target-path: "target"
   clean-targets:
     - "target"
     - "dbt_packages"

   models:
     my_dbt_project:
       silver:
         +schema: silver
         +materialized: incremental
         +incremental_strategy: merge
       gold:
         +schema: gold
         +materialized: table
   ```

1. Keep the default command **build**, which runs the models and their tests.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/dbt-job-editor.png" alt-text="Screenshot of the dbt job editor with the silver and gold folders and a model open.":::

## Create the pipeline

1. Select **+ New item** > **Pipeline**, enter **Zava_Medallion_Pipeline**, and select **Create**.

1. Select **Pipeline activity** > **Copy job**. On the **General** tab, name the activity **Copy to bronze**. On the **Settings** tab, for **Connection**, select an existing Copy job connection, or select **Browse all** > **Copy job** to create one and sign in. Then select your workspace and **Zava_Copy_to_Bronze**.

1. On the **Activities** tab, add a [dbt job activity](dbt-job-activity.md) named **Transform with dbt**. Set its connection the same way, with a dbt job connection. Then select your workspace and **Zava_dbt_Transform**, and keep the **Advanced settings** defaults.

1. Drag the green **On success** handle of **Copy to bronze** onto **Transform with dbt**, so the dbt job runs only after a successful copy. Then select **Home** > **Save**.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/pipeline-copy-job-dbt-job.png" alt-text="Screenshot of the pipeline canvas with Copy to bronze linked on success to Transform with dbt." lightbox="media/copy-job-dbt-job-watermark-tutorial/pipeline-copy-job-dbt-job.png":::

The pipeline runs the dbt job every time, even when Copy job copies no rows. A run with nothing new merges no rows into silver, and the run after a failure retries whatever the failed run left unfinished.

## Run the first load and check the results

1. Select **Home** > **Run**, and wait until both activities show **Succeeded** on the **Output** tab, which takes several minutes.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/first-run-output.png" alt-text="Screenshot of the Output tab showing Copy to bronze and Transform with dbt as Succeeded." lightbox="media/copy-job-dbt-job-watermark-tutorial/first-run-output.png":::

1. In **Zava_Analytics**, select **New SQL query**, and run the following query. It counts silver orders by `extracted_at`, the time Copy job extracted them from the source.

   ```sql
   SELECT extracted_at, COUNT(*) AS orders
   FROM dbt_silver.orders
   GROUP BY extracted_at
   ORDER BY extracted_at;
   ```

   The query returns one row with 20 orders. The first run is a full load, so every order has the same `extracted_at`. The dbt job also built the gold table, `dbt_gold.daily_sales`.

## Run with changes

1. In **Zava_Source**, run the following script. It adds and changes rows.

   ```sql
   -- customers: 2 new, 1 changed
   INSERT INTO dbo.customers (customer_id, customer_name, city, loyalty_tier, updated_at)
   VALUES
       (11, 'Kai Johnson', 'Auckland',  'Bronze', SYSUTCDATETIME()),
       (12, 'Noor Haddad', 'Dubai',     'Silver', SYSUTCDATETIME());

   UPDATE dbo.customers
   SET loyalty_tier = 'Gold', updated_at = SYSUTCDATETIME()
   WHERE customer_id = 3;

   -- products: 1 price change, 1 product discontinued (a soft delete)
   UPDATE dbo.products
   SET unit_price = 74.99, updated_at = SYSUTCDATETIME()
   WHERE product_id = 1;

   UPDATE dbo.products
   SET is_active = 0, updated_at = SYSUTCDATETIME()
   WHERE product_id = 6;

   -- orders: 5 new, 3 shipped
   INSERT INTO dbo.orders (order_id, customer_id, product_id, order_date, quantity, unit_price, order_status, updated_at)
   SELECT
       n.n,
       ((n.n - 1) % 12) + 1,
       p.product_id,
       CAST(SYSUTCDATETIME() AS DATE),
       1,
       p.unit_price,
       'Placed',
       SYSUTCDATETIME()
   FROM (VALUES (21), (22), (23), (24), (25)) AS n(n)
   JOIN dbo.products AS p
       ON p.product_id = ((n.n - 1) % 5) + 1;

   UPDATE dbo.orders
   SET order_status = 'Shipped', updated_at = SYSUTCDATETIME()
   WHERE order_id IN (1, 2, 3);
   ```

1. Run the pipeline, and then run the query again.

   The query now returns two rows: 17 unchanged orders keep their first `extracted_at`, and the 8 new or changed orders (5 new, 3 shipped) have a new one. Copy job copied only those 8 orders, and silver merged only those. Customers and products work the same way, and you don't change any setting between runs.

## Recover from a failed model

1. In **Zava_Source**, run the following script. Order 27's quantity of 2,000,000,000 overflows the silver order amount.

   ```sql
   -- Changes all three tables. Order 27 has a quantity typed as 2,000,000,000 by mistake.

   UPDATE dbo.customers
   SET loyalty_tier = 'Silver', updated_at = SYSUTCDATETIME()
   WHERE customer_id = 5;

   UPDATE dbo.products
   SET unit_price = 12.99, updated_at = SYSUTCDATETIME()
   WHERE product_id = 2;

   UPDATE dbo.orders
   SET order_status = 'Cancelled', updated_at = SYSUTCDATETIME()
   WHERE order_id = 10;

   INSERT INTO dbo.orders (order_id, customer_id, product_id, order_date, quantity, unit_price, order_status, updated_at)
   VALUES
       (26, 4, 2, CAST(SYSUTCDATETIME() AS DATE), 2,          12.99, 'Placed', SYSUTCDATETIME()),
       (27, 9, 1, CAST(SYSUTCDATETIME() AS DATE), 2000000000, 74.99, 'Placed', SYSUTCDATETIME());
   ```

1. Run the pipeline. **Transform with dbt** fails, and so does the run.

1. On the **Output** tab, select **Transform with dbt** to open its details. The failure reason names an arithmetic overflow in the `orders` model. Open the **Monitoring URL** to see each model: `orders` shows **Error**, `daily_sales` **Skipped**, and `customers` and `products` **Success**.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/dbt-job-failed-model.png" alt-text="Screenshot of the dbt run details, where the lineage view marks the orders model as failed and daily_sales as skipped.":::

1. In **Zava_Source**, run the following script to fix the order, and then run the pipeline again.

   ```sql
   -- Fixes the quantity of order 27. Setting updated_at lets Copy job pick up the fix.
   UPDATE dbo.orders
   SET quantity = 2, updated_at = SYSUTCDATETIME()
   WHERE order_id = 27;
   ```

   The `orders` model now picks up the rows from both runs, and `daily_sales` is rebuilt. You don't need a reset, because the newest `extracted_at` in silver orders didn't change when the model failed. Because `dbt build` skips the models that depend on a failed model, `daily_sales` is never built from incomplete silver data.

## Fix hard deletes and late-arriving rows

A watermark can't detect a hard delete, which leaves no new `updated_at`, or a late-arriving row, whose `updated_at` is older than the watermark.

1. In **Zava_Source**, run the following script. It deletes orders 19 and 20 and adds order 28 with an old `updated_at`.

   ```sql
   DELETE FROM dbo.orders WHERE order_id IN (19, 20);

   INSERT INTO dbo.orders (order_id, customer_id, product_id, order_date, quantity, unit_price, order_status, updated_at)
   VALUES (28, 2, 4, '2026-06-01', 1, 39.95, 'Placed', '2026-06-01T00:00:00');
   ```

1. Run the pipeline, and then run the following query in **Zava_Analytics**.

   ```sql
   SELECT order_id FROM dbt_silver.orders WHERE order_id IN (19, 20, 28);
   ```

   The run succeeds but copies no orders, so the query returns orders 19 and 20, which no longer exist in the source, and not order 28. To fix both, reload the table:

1. In **Zava_Copy_to_Bronze**, select **Reset** on the toolbar. Select **Select tables to reset**, select **dbo.orders**, and select **OK**. Then select **OK** again to confirm. The next run copies the whole table again and, because **Overwrite destination on full load** is selected, replaces the rows in `bronze.orders`.

   :::image type="content" source="media/copy-job-dbt-job-watermark-tutorial/copy-job-reset-orders.png" alt-text="Screenshot of the Reset pane with dbo.orders selected.":::

1. In the pipeline, select **Transform with dbt**. On the **Settings** tab, expand **Advanced settings**, and select **Full refresh**. An incremental merge only inserts and updates rows, so the deleted orders stay in silver until a full refresh rebuilds silver and gold from bronze.

1. Select **Run**, and when prompted, select **Save and run**. Then run the query again. It now returns only order 28: orders 19 and 20 are gone from every layer, and order 28 is in every layer.

1. Clear **Full refresh**, and select **Home** > **Save**. If you leave it selected, every run rebuilds silver and gold from all of bronze.

For late-arriving rows, the reset is enough. The next run gives every row it copies a new `extracted_at`, so the late rows reach silver and gold. For hard deletes, you also need **Full refresh**, because a merge doesn't remove rows. On a large project, a full refresh of every model can exceed the dbt job's [one-hour run limit](dbt-job-overview.md#limitations) and fail. To avoid that, also set **Select**: for example, `orders+` rebuilds only `orders` and the models that depend on it, which here is `daily_sales`. Clear **Select** afterward, or later runs skip the other models.

## Related content

- [dbt job in Microsoft Fabric](dbt-job-overview.md)
- [Incremental copy in Copy job](incremental-copy-job.md)
- [Audit columns in Copy job](audit-columns-copy-job.md)
- [Understand medallion architecture for Fabric with OneLake](../onelake/onelake-medallion-lakehouse-architecture.md)
- [Change data capture (CDC) in Copy job](cdc-copy-job.md)
