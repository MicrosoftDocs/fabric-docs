---
title: Enhanced Monitoring error reference for Azure SQL Database mirroring
description: Understand database-level SQL Publisher errors surfaced by Enhanced Monitoring for Azure SQL Database mirroring in Microsoft Fabric.
author: NikolicNat
ms.author: nanikolic
ms.topic: troubleshooting
ms.date: 10/27/2026
---

# Enhanced Monitoring error reference for Azure SQL Database mirroring

Enhanced Monitoring makes [Azure SQL Database mirroring in Microsoft Fabric](azure-sql-database.md) more transparent by surfacing database-level SQL Publisher errors in the Fabric monitoring experience. When the source database can't replicate changes to OneLake, the mirrored database status can show **Running with warning** together with an error code.

> [!NOTE]
> Enhanced Monitoring for Azure SQL Database mirroring is in preview.

Use the error code shown in the Fabric monitoring experience to find the explanation and recommended action in the following table.

Many replication errors are transient, and mirroring retries them automatically. If the condition persists, follow the recommended action and contact Microsoft Support when directed. Don't stop or restart mirroring unless the recommended action or Microsoft Support instructs you to do so.

## Check the latest error

When multiple SQL Publisher errors occur, the Fabric monitoring experience might continue to display the first error that was retrieved. To check the latest error details, connect to the source Azure SQL database and run the following query:

```sql
SELECT *
FROM sys.dm_change_feed_errors;
```

Use the latest error details and timestamp when you troubleshoot the condition or open a support request.

## Database-level error reference

The following database-level errors can interrupt replication to OneLake and appear in the Fabric monitoring experience. Table-level and initial snapshot errors aren't included in the current Enhanced Monitoring scope.

| Error code | What it means | Recommended action |
|---|---|---|
| **22609** | Source database couldn't signal that the database must be re-initialized. | Source Database retries the notification automatically. If the warning persists, query `sys.dm_change_feed_errors` for the latest details. If needed, contact Microsoft Support. |
| **22637** | The database re-initialization failed. | Retry mirroring, if failure repeats review the latest details in `sys.dm_change_feed_errors` and contact Microsoft Support with the database name, error details, and time of failure. |
| **22638** | Source database couldn't publish the signal for a newly added table. | Confirm the table is configured correctly, then retry. If it persists, contact Microsoft Support. |
| **22649** | Source database couldn't publish its health signal (heartbeat). | Confirm that the Fabric capacity is available and isn't paused. Mirroring retries automatically. If heartbeats don't resume, query `sys.dm_change_feed_errors` and contact Microsoft Support. |
| **22726** | The source database didn't have enough resources to process the change feed. | Reduce concurrent workload or scale the source database, and allow mirroring to retry. If the warning persists, contact Microsoft Support. |
| **22727** | Source database couldn't initialize its connection to OneLake. | This condition is usually transient, and mirroring retries automatically. If it doesn't recover, query `sys.dm_change_feed_errors` and contact Microsoft Support. |
| **22731** | Source database encountered an error while replicating changes to OneLake. | Confirm that the Fabric capacity is available and that connectivity and permissions to OneLake are intact. Mirroring retries automatically. If the warning persists, contact Microsoft Support. |
| **22736** | Mirroring couldn't write data to OneLake. | Confirm that the Fabric capacity is available and isn't paused, and verify that OneLake permissions and connectivity are intact. Allow mirroring to retry. If the warning persists, contact Microsoft Support. |
| **22747** | Another change-feed operation is already using a required database resource. | Wait for the in-progress operation to finish. If the warning persists, query `sys.dm_change_feed_errors` and contact Microsoft Support. |
| **22771** | Source database couldn't prepare change data for replication. | Mirroring retries automatically. If the warning persists, query `sys.dm_change_feed_errors` and contact Microsoft Support. |
| **22774** | Mirroring encountered a transient error. | No immediate action is required. Mirroring retries automatically. If the warning persists, query `sys.dm_change_feed_errors` and contact Microsoft Support. |
| **22777** | Mirroring reported a failure while processing changes. | Review the latest details in `sys.dm_change_feed_errors`. If the warning persists, contact Microsoft Support. |
| **22781** | Mirroring couldn't process the source database transaction log to capture changes. | Mirroring retries automatically. If change capture doesn't resume, query `sys.dm_change_feed_errors` and contact Microsoft Support. |
| **22782** | Mirroring couldn't publish a batch of captured changes to OneLake. | Confirm that the Fabric capacity and OneLake are available, and allow mirroring to retry. If the warning persists, contact Microsoft Support. |
| **22783** | Mirroring couldn't finalize the latest set of changes. | Mirroring retries automatically. If the warning persists, query `sys.dm_change_feed_errors` and contact Microsoft Support. |

## Related content

- [Troubleshoot Fabric mirrored databases from Azure SQL Database](azure-sql-database-troubleshoot.md)
- [Monitor Fabric mirrored database replication](monitor.md)
- [Troubleshoot Fabric mirrored databases](troubleshooting.md)
