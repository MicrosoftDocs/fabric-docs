---
title: "Monitor Microsoft Fabric HorizonDB mirroring"
description: Use the replication monitor to check database and table mirroring status, rows replicated, and last completed time for Fabric HorizonDB.
ms.reviewer: scoriani
ms.date: 12/09/2026
ms.topic: how-to
ms.search.form: Fabric HorizonDB replication monitor
ai-usage: ai-assisted
---
# Monitor Microsoft Fabric HorizonDB mirroring

Fabric HorizonDB mirroring has its own status and lifecycle. Monitor it independently from the PostgreSQL database, the SQL analytics endpoint, semantic models, and reports.

Use the replication monitor in the HorizonDB database to review the current mirroring status of the database and of each table.

> [!IMPORTANT]
> Fabric HorizonDB is in public preview. Capabilities, limits, and behavior might change before general availability. For more information, see [Microsoft Fabric preview features](../../fundamentals/preview.md).

## Open the replication monitor

1. Open the HorizonDB database in the Fabric portal.
1. Select the **Replication** tab.
1. Select **Monitor replication**. The button is available after the database finishes loading.

The replication monitor opens in a pane next to the editor. The top of the pane shows the database name.


The monitor loads its data when it opens. It doesn't refresh automatically. To load the latest status, select the **Refresh monitor to track replication** button at the top of the pane. To close the pane, select **Close**.

If loading takes longer than 30 seconds, the monitor shows a timeout message. Replication can still be running. Select refresh to try again.

## Review database status

The top of the replication monitor shows:

- **Status**: The overall mirroring status for the database.
- **Database ID**: The Fabric item ID of the database. Include it when you contact support.
- **Error**: Shown only when the service reports an error or warning. Read the complete message before you change the source database.

The database **Status** can be:

| Status | Meaning |
|---|---|
| **Running** | Mirroring is starting, running, or resuming, and no error is reported. |
| **Running with warnings** | Mirroring is recovering, or it's running, starting, or resuming with a reported condition. If the service reports a message, it appears in **Error**. |
| **Pausing** or **Paused** | Mirroring is pausing or paused. |
| **Stopping** or **Stopped** | Mirroring is stopping or stopped, and no error is reported. |
| **Failed** | Mirroring stopped with an error. Check **Error**. |
| **Unknown** | The monitor can't determine the current status. Refresh the monitor. If the status remains unknown, check the database state and any error details. |


## Review table status

The **Table list** section shows one row for each table that mirroring reports:

| Column | Description |
|---|---|
| **Name** | The table name. |
| **Status** | The table's mirroring status. When an information icon appears next to the status, hover over it to see the reason. |
| **Rows replicated** | The number of rows that mirroring processed for the table. |
| **Last completed** | The last mirroring refresh time for the table. A dash (`--`) means that no refresh time is reported. |

A table **Status** can be:

| Status | Meaning |
|---|---|
| **Running** | The table is mirroring. This status includes the initial copy and reseeding. |
| **RunningWithWarnings** | The table is mirroring, and the service reported a nonfatal condition. Hover over the information icon to see it. |
| **Stopped** | Mirroring is stopped for the table. |
| **Failed** | Mirroring stopped for the table because of an error. Hover over the information icon to see it. |
| **NotSupported** | The table doesn't meet mirroring eligibility requirements. Hover over the information icon to see the reason, and see [Mirroring limitations](mirroring-limitations.md). |
| **Unknown** | The monitor can't determine the table's status. |

To find tables in a large list:

- Enter text in **Filter by keyword** to filter the list, for example by table name.
- Select **Filter**, and select one or more statuses. Select **Clear Filters** to show all tables again.
- Select a column header to sort by that column. Select it again to reverse the order.


If the monitor can't load some table data, it shows the tables that it could load and the message **Some table monitoring data could not be loaded. The list may be incomplete.** Refresh the monitor before you draw conclusions from the list.

If the database has 500 or more tables, the **Error** area shows **Table count exceeds limit**. The table list might not include every table.

## Interpret replication signals

| Signal | What it tells you | What it doesn't prove |
|---|---|---|
| Database **Running** | The mirroring process for the database is active | That every table is current or eligible |
| Table **Running** | The table is mirroring, including initial copy or reseed | That the initial copy or reseed is complete |
| **Rows replicated** | Rows processed by mirroring for the table | That the analytical row count equals the source row count |
| **Last completed** | When mirroring last completed a refresh for the table | A numeric freshness guarantee |
| **NotSupported** | The source doesn't meet the released eligibility contract | That the source table itself is invalid |
| **Failed** or **Stopped** | Mirroring can't currently continue for the affected scope | That the PostgreSQL database is unavailable |

Interpret the displayed details rather than relying only on a color or summary state.

## Validate source and analytical data

Use stable aggregates and high-water marks instead of comparing rapidly changing row sets.

On the PostgreSQL endpoint:

```sql
SELECT
    count(*) AS source_order_count,
    max(order_id) AS source_latest_order_id,
    max(created_at) AS source_latest_created_at
FROM horizon_sample.orders;
```

Run the PostgreSQL query as the database creator. Then run an equivalent query against the generated SQL analytics endpoint, using the schema name displayed there if it differs from `horizon_sample`. Record the time of both queries.

If the values differ:

1. Wait for active source transactions to commit.
1. Refresh the replication monitor, and review the table's **Status** and **Last completed** time.
1. Check whether the table is still in its initial copy or reseeding.
1. Confirm that recent DDL and data types remain eligible.
1. Repeat the comparison without changing the source data.

## Monitor source conditions

Check active transactions that can delay a consistent change boundary:

```sql
SELECT
    activity.pid,
    activity.usename,
    activity.application_name,
    activity.xact_start,
    clock_timestamp() - activity.xact_start AS transaction_age,
    activity.state
FROM pg_catalog.pg_stat_activity AS activity
WHERE activity.xact_start IS NOT NULL
  AND activity.pid <> pg_backend_pid()
ORDER BY activity.xact_start;
```

This query shows PostgreSQL sessions, not mirroring status. Use it as supporting evidence only.

## Respond to common states

| State | Response |
|---|---|
| Table **Running** soon after creation or a reseed | Allow the initial copy or reseed to finish, limit disruptive DDL, and refresh the monitor to check **Last completed**. |
| **Running** but data is behind | Check workload volume, long transactions, dependency state, and consumer freshness requirements. |
| **Running with warnings** or **RunningWithWarnings** | Review **Error** or the table's information icon, and refresh the monitor to see whether the condition clears. |
| **NotSupported** | Review the reason in the information icon, compare keys and types with the released eligibility matrix, and redesign the analytical projection if required. |
| **Failed** or **Stopped** | Preserve the error, the **Database ID**, source DDL history, and the last completed time before changing the source. |
| Database healthy, mirroring failed | Troubleshoot the integration. Don't restart or modify PostgreSQL without evidence that the database caused the failure. |

## Establish an operational checklist

For important analytical consumers, record:

- The mirrored tables they depend on.
- Their maximum acceptable data age.
- The source timestamp displayed to users.
- The response when a table is failed, stopped, or reseeding.
- The owner for PostgreSQL, mirroring, semantic model, and report incidents.
- The evidence required before support escalation.

## Related content

- [Database mirroring in Fabric HorizonDB](mirroring-overview.md).
- [Troubleshoot Fabric HorizonDB mirroring](mirroring-troubleshooting.md).
- [Mirroring limitations](mirroring-limitations.md).
- [Query the SQL analytics endpoint](query-sql-analytics-endpoint.md).
