---
title: DeltaFlow output transformation (preview)
description: Learn how DeltaFlow transforms raw Debezium CDC events into analytics-ready tabular output with flattened columns and metadata fields.
ms.reviewer: arindamc
ms.topic: concept-article
ms.custom: sfi-image-nochange
ms.date: 12/09/2026
ms.search.form: Eventstream Overview
ai-usage: ai-assisted
---

# DeltaFlow output transformation (preview)

DeltaFlow is a preview capability in Fabric eventstreams that transforms raw change
data capture (CDC) events into tabular change records. Source table columns appear
alongside metadata columns that describe each change, instead of inside a nested
Debezium envelope.

This article explains the output shape, metadata columns, and how inserts, updates,
and deletes appear in the output.

To enable DeltaFlow, select **Analytics-ready events & auto-updated schema** during
the **Schema handling** step for a
[supported CDC source](./overview.md#analytics-ready-cdc-streams-with-deltaflow-preview).
For a setup example, see
[Azure SQL Database CDC schema handling](./add-source-azure-sql-database-change-data-capture.md#schema-handling-page).
The **Raw CDC events** option doesn't apply the DeltaFlow transformation.

## Raw Debezium CDC event structure

CDC connectors powered by Debezium emit change events as JSON envelopes. The
following example includes row data before and after a change, source metadata,
and the operation type:

```json
{
  "before": null,
  "after": {
    "OrderID": 1001,
    "CustomerName": "Contoso Ltd",
    "OrderTotal": 249.99,
    "OrderDate": "2026-03-01"
  },
  "source": {
    "version": "2.x",
    "connector": "sqlserver",
    "name": "fabsql",
    "ts_ms": 1772841600000,
    "db": "SalesDB",
    "schema": "dbo",
    "table": "Orders"
  },
  "op": "c",
  "ts_ms": 1772841600123
}
```

To query `OrderTotal` in this format, you need to extract it from the `after`
object.

## DeltaFlow transformed output

DeltaFlow removes the Debezium envelope and emits tabular change records. Source
table columns appear as top-level columns, followed by metadata columns. The
following table illustrates the output shape for an insert:

| OrderID | CustomerName | OrderTotal | OrderDate | __dbz_operation | __dbz_timestamp | __dbz_server | __dbz_schema | __dbz_table |
|---------|-------------|------------|-----------|-----------------|-----------------|--------------|-------------|-------------|
| 1001 | Contoso Ltd | 249.99 | 2026-03-01 | Insert | 2026-03-07T00:00:00Z | fabsql | dbo | Orders |

You can query these columns with KQL or other analytics tools without extracting
them from the Debezium envelope.

## Metadata columns

DeltaFlow adds the following metadata columns to every output row:

| Column | Description |
|--------|-------------|
| `__dbz_operation` | The type of change operation. Valid values: `Insert`, `Delete`, `Pre_Update`, `Post_Update`. |
| `__dbz_timestamp` | The timestamp of when the change event was captured. |
| `__dbz_server` | The logical name of the source database server as configured in the CDC connector. |
| `__dbz_schema` | The schema name of the source table (for example, `dbo`, `public`). |
| `__dbz_table` | The name of the source table where the change originated. |

## Operation types

DeltaFlow emits one row for an insert or delete and two rows for an update:

| Operation | `__dbz_operation` value | When it occurs |
|-----------|------------------------|----------------|
| Insert | `Insert` | When you insert a new row into the source table, or when a data snapshot captures an existing row. |
| Update | `Pre_Update` and `Post_Update` | When you update an existing row in the source table. DeltaFlow emits two rows: the state before the change and the state after. |
| Delete | `Delete` | When you delete a row from the source table. |

These records describe changes; they aren't a materialized view of the current
source table.

The following examples omit `__dbz_server`, `__dbz_schema`, and `__dbz_table`
for brevity.

### Initial snapshot

If the configured snapshot mode includes an initial data snapshot, each captured
row appears as an `Insert` operation in the DeltaFlow output:

| OrderID | CustomerName | OrderTotal | OrderDate | __dbz_operation | __dbz_timestamp |
|---------|-------------|------------|-----------|-----------------|-----------------|
| 1001 | Contoso Ltd | 249.99 | 2026-03-01 | Insert | 2026-03-07T00:00:00Z |
| 1002 | Fabrikam Inc | 150.00 | 2026-03-02 | Insert | 2026-03-07T00:00:00Z |

Whether the connector continues streaming depends on its snapshot mode. For
example, Azure SQL Database CDC uses `Initial` for a snapshot followed by
streaming, `InitialOnly` for a snapshot without subsequent streaming, and `NoData`
to skip the initial table data. For details, see the connector's
[snapshot settings](./add-source-azure-sql-database-change-data-capture.md#configure-and-connect-to-azure-sql-database-cdc).

### Insert

When you add a new row to the source table, DeltaFlow emits a single row with the
operation `Insert`:

| OrderID | CustomerName | OrderTotal | OrderDate | __dbz_operation | __dbz_timestamp |
|---------|-------------|------------|-----------|-----------------|-----------------|
| 1003 | Adventure Works | 75.50 | 2026-03-08 | Insert | 2026-03-08T14:30:00Z |

### Update

When you modify an existing row in the source table, DeltaFlow emits two rows with the same timestamp:
one for the state before the change (`Pre_Update`) and one for the state after
(`Post_Update`):

| OrderID | CustomerName | OrderTotal | OrderDate | __dbz_operation | __dbz_timestamp |
|---------|-------------|------------|-----------|-----------------|-----------------|
| 1001 | Contoso Ltd | 249.99 | 2026-03-01 | Pre_Update | 2026-03-09T09:15:00Z |
| 1001 | Contoso Ltd | **299.99** | 2026-03-01 | Post_Update | 2026-03-09T09:15:00Z |

In this example, `OrderTotal` changes from 249.99 to 299.99. Both states are
preserved, so you can compare values, track field-level changes, or build audit
trails.

### Delete

When you delete a row from the source table, DeltaFlow emits a single row with the
operation `Delete`, containing the last known values of the row:

| OrderID | CustomerName | OrderTotal | OrderDate | __dbz_operation | __dbz_timestamp |
|---------|-------------|------------|-----------|-----------------|-----------------|
| 1002 | Fabrikam Inc | 150.00 | 2026-03-02 | Delete | 2026-03-09T10:00:00Z |

## Schema and destination table mapping

When you route a DeltaFlow-enabled stream to a supported destination such as an
eventhouse, DeltaFlow automatically:

1. Creates destination tables that match the source table structure, with the
   source columns and five metadata columns.
1. Manages schema evolution. When source tables change, such as when columns are
   added or new tables are created, DeltaFlow detects the changes, updates the
   registered schemas, and adjusts the destination tables accordingly.

For a destination example, see
[View DeltaFlow analytics-ready output](./add-source-azure-sql-database-change-data-capture.md#view-deltaflow-analytics-ready-output-preview)
in the Azure SQL Database CDC connector documentation. Follow your connector's
documentation for source and destination setup.

## Related content

- [DeltaFlow in the Eventstreams overview](./overview.md#analytics-ready-cdc-streams-with-deltaflow-preview)
- [Add Azure SQL Database CDC source](./add-source-azure-sql-database-change-data-capture.md)
- [Add Azure SQL Managed Instance CDC source](./add-source-azure-sql-managed-instance-change-data-capture.md)
- [Add SQL Server on VM CDC source](./add-source-sql-server-change-data-capture.md)
- [Add PostgreSQL Database CDC source](./add-source-postgresql-database-change-data-capture.md)
