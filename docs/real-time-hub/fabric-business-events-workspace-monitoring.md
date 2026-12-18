---
title: Business event error logs in workspace monitoring
description: Use business event error logs in workspace monitoring to find out why events weren't delivered to a consumer, what each error means, and how to fix it.
author: prithads
ms.author: daspritha
ms.topic: reference
ms.date: 12/18/2026
ai-usage: ai-assisted
---

# Business event error logs in workspace monitoring (preview)

Business event error logs are part of [workspace monitoring](../fundamentals/workspace-monitoring-overview.md). When Fabric can't deliver business events to a consumer, such as an Activator or an eventstream, it writes a record to the `BusinessEventErrorLogs` table in your monitoring KQL database. Use these records to find the affected consumer, understand why delivery stopped, and decide what to do next.

[!INCLUDE [preview-note](includes/preview-note.md)]

## Prerequisites

- Workspace monitoring is configured for the workspace that contains the consumer, and data collection is turned on. For more information, see [Configure workspace monitoring](../fundamentals/enable-workspace-monitoring.md).
- You have permission to query the monitoring KQL database. Workspace contributors can query it, and other users can get shared access.

## Access the logs

1. Open the Monitoring item for the workspace that contains the consumer.
1. Open its monitoring KQL database, select the **BusinessEventErrorLogs** table, and then select **Query data**.

If the **BusinessEventErrorLogs** table isn't in the database, workspace monitoring might have been turned on before business event error logs became available. To add the table, disable and reenable workspace monitoring. For more information, see [Troubleshooting](../fundamentals/enable-workspace-monitoring.md#troubleshooting).

## What's logged

Fabric writes a record in two situations: when delivery to a consumer is paused, and when an event can't be delivered. Each record identifies the consumer and includes an error category in `ErrorCategory` and a message in `ErrorMessage`.

> [!NOTE]
> During the preview, Fabric logs only the errors described in this article.  This article will be updated as coverage expands.

### Paused delivery

Delivery to a consumer is paused when a condition prevents the consumer from receiving events. While delivery is paused, Fabric keeps undelivered events for up to 24 hours, so resolve the cause promptly.

| Reason | ErrorCategory | What to do |
|---|---|---|
| The consumer's capacity is paused. | `CapacityError` | Resume the capacity within 24 hours to continue delivery. For more information, see [Pause and resume your capacity](../enterprise/pause-resume.md). |
| The consumer's capacity is throttled. | `CapacityError` | Wait for the overload to clear, or increase the capacity. For more information, see [Understand capacity throttling](../enterprise/throttling.md). |
| The capacity assigned to the consumer's workspace was deprovisioned. | `CapacityError` | Assign the workspace to an active capacity. |
| The data access permission used for event delivery was removed. | `AuthorizationFailed` | Verify that the identity used for event delivery has the required permissions on the business event schema. For more information, see [Manage data access for business events](business-events/manage-business-events-data-access.md). |
| An authorization check failed. | `AuthorizationFailed` | Verify that the identity used for event delivery has the required permissions on the business event schema. |
| The consumer item was deleted. | `ConsumerUnavailable` | Delivery to this consumer can't continue. If you still need the events, create a new consumer for the business event. |
| The reason isn't available. | `PauseReasonUnknown` | If the issue persists, contact Microsoft Support. |

Deleting a rule in an Activator doesn't remove the consumer, so it doesn't produce a `ConsumerUnavailable` record. The record appears when the consumer item itself, such as the Activator or eventstream, is deleted.

### Delivery failures

When Fabric can't deliver an event after retrying, it writes a record with `ErrorCategory` set to `InternalServerError`. `ErrorMessage` starts with an EG code that identifies the failure. These failures come from the delivery service, not from the consumer's configuration.

If delivery failures continue for a consumer, contact Microsoft Support. Include the EG code, `WorkspaceId`, `ItemId`, `Timestamp`, and `OperationId` from the record.

| Code | Failure |
|---|---|
| EG1001 | Consumer not found |
| EG1002 | Consumer resource not found |
| EG1003 | Request rejected |
| EG1004 | Payload too large |
| EG1005 | Access denied (HTTP 403) |
| EG1006 | Consumer full |
| EG1007 | Timed out |
| EG1008 | Consumer busy |
| EG1009 | Authentication failed (HTTP 401) |

## Log schema

The `BusinessEventErrorLogs` table contains the following columns. Column names are case-sensitive in KQL.

| Column | Type | Description |
|---|---|---|
| Timestamp | datetime | Date and time (UTC) of the delivery attempt that failed or detected the pause. It isn't the time the event was published. |
| OperationName | string | Always `EventDelivery`. |
| OperationId | string | Unique identifier of the record. |
| Status | string | Always `Failed`. |
| WorkspaceId | string | ID of the workspace that contains the consumer. |
| ItemId | string | ID of the consumer item. Use it to identify the consumer. |
| ItemKind | string | Type of the consumer item: `ReflexProject` for an Activator, or `EventStream` for an eventstream. |
| CapacityId | string | ID of the capacity that the consumer's workspace uses. |
| CustomerTenantId | string | Microsoft Entra tenant ID. |
| Level | string | Severity level of the record, when populated. |
| Region | string | Fabric region, when populated. |
| WorkspaceMonitoringTableName | string | Name of the monitoring table: `BusinessEventErrorLogs`. |
| ErrorCategory | string | Error category: `CapacityError`, `AuthorizationFailed`, `ConsumerUnavailable`, `PauseReasonUnknown`, or `InternalServerError`. |
| ErrorMessage | string | Cause and, for most errors, the recommended action, followed by a **Learn more** link to this article. Delivery failure messages start with an EG code. |
| Count | long | Number of failed events in the one-minute reporting window. For paused delivery, `Count` is 1 and shows only that the pause occurred, so don't use it to count affected events. |

The table also contains the `ItemName`, `WorkspaceName`, `CapacityName`, `CorrelationId`, `Identity`, `DurationMs`, and `SchemaName` columns. These columns are empty or 0 for business event error logs.

## Investigate a failure

1. Read `ErrorCategory` to identify the type of issue.
1. Read `ErrorMessage` for the cause and the recommended action. For delivery failures, look up the EG code in [Delivery failures](#delivery-failures), and contact Microsoft Support if the failures continue.
1. Use `WorkspaceId` and `ItemId` to locate the affected consumer.
1. For capacity errors, use `CapacityId` to identify the capacity.

## Example: troubleshoot an Activator that stopped receiving events

You own an Activator that reacts to a business event, and its notifications stop. Workspace monitoring is turned on for the workspace that contains the Activator.

To investigate:

1. Open the monitoring KQL database for the workspace, as described in [Access the logs](#access-the-logs).
1. Query the records for your Activator, newest first. Replace `<Activator item ID>` with the ID in the Activator's URL.

    ```kusto
    BusinessEventErrorLogs
    | where ItemId == "<Activator item ID>"
    | order by Timestamp desc
    ```

1. Compare the newest record's `Timestamp` with the time notifications stopped, and then read `ErrorCategory` and `ErrorMessage`.

The following record is an example. The values are illustrative, and the IDs are placeholders.

| Column | Value |
|---|---|
| Timestamp | 2026-11-25 10:12:39 |
| OperationName | EventDelivery |
| OperationId | `<operation ID>` |
| Status | Failed |
| WorkspaceId | `<workspace ID>` |
| ItemId | `<Activator item ID>` |
| ItemKind | ReflexProject |
| CapacityId | `<capacity ID>` |
| CustomerTenantId | `<tenant ID>` |
| ErrorCategory | AuthorizationFailed |
| ErrorMessage | Event delivery has paused because the required data access permission is no longer available. To resolve, verify that the identity used for event delivery has the required permissions on the Business Event Schema. Learn more: https://aka.ms/fabric-business-events-workspace-monitoring |
| Count | 1 |

### Read the record

- `ErrorCategory` is `AuthorizationFailed`, so the cause is a missing permission.
- `ErrorMessage` says that delivery paused because the required data access permission is no longer available, and tells you to verify the permissions of the identity used for event delivery.
- `WorkspaceId` and `ItemId` identify the Activator. `ReflexProject` is how an Activator appears in `ItemKind`.
- `Count` is 1 because the record reports that the pause occurred. It doesn't count affected events.

### Resolve the issue

Verify that the identity used for event delivery has the required permissions on the business event schema. For more information, see [Manage data access for business events](business-events/manage-business-events-data-access.md). Fabric keeps undelivered events for up to 24 hours while delivery is paused, so resolve the cause promptly.

### What to expect afterward

Fabric reports a pause when it first detects it, and it doesn't add a record for every event while delivery stays paused for the same reason. If the pause continues, Fabric reports it again after about 24 hours. A missing newer record doesn't mean that delivery resumed, so confirm that the Activator receives events again.

## How records are generated

- Fabric groups delivery failures by consumer and failure type in one-minute windows, so one record can represent several failed events. `Count` shows how many. Retries aren't reported; only failures that reach a final outcome are.
- Fabric reports paused delivery once, when it first detects the pause. It reports again if the reason changes, if delivery resumes and pauses again, or if the pause continues for about 24 hours.
- Records typically appear in the monitoring database within 10 minutes of the failure. `Timestamp` is the time of the failure, not the time the record became available. To find records by arrival time, use `ingestion_time()`.
- Monitoring is best effort and independent of event delivery. Records can be duplicated, and some can be lost if a process restarts.
- Records contain workspace, consumer, capacity, and tenant identifiers, an error category, a predefined message, and a count. They don't contain event payloads.

## Sample queries

Run these queries in the monitoring KQL database. Adjust the time range to match your investigation.

### Review recent errors

```kusto
BusinessEventErrorLogs
| where Timestamp > ago(24h)
| project Timestamp, WorkspaceId, ItemId, ItemKind, ErrorCategory, ErrorMessage, Count
| order by Timestamp desc
```

### Find consumers with paused delivery

This query returns the latest pause record for each consumer in the last seven days.

```kusto
BusinessEventErrorLogs
| where Timestamp > ago(7d)
| where ErrorCategory in ("CapacityError", "AuthorizationFailed", "ConsumerUnavailable", "PauseReasonUnknown")
| summarize arg_max(Timestamp, ErrorCategory, ErrorMessage) by WorkspaceId, ItemId, ItemKind
| order by Timestamp desc
```

### Summarize delivery failures by error code

```kusto
BusinessEventErrorLogs
| where Timestamp > ago(7d)
| where ErrorCategory == "InternalServerError"
| extend ErrorCode = extract(@"^(EG\d{4})", 1, ErrorMessage)
| summarize FailedEvents = sum(Count) by WorkspaceId, ItemId, ItemKind, ErrorCode
| order by FailedEvents desc
```

### Chart failed events over time

```kusto
BusinessEventErrorLogs
| where Timestamp > ago(7d)
| where ErrorCategory == "InternalServerError"
| extend ErrorCode = extract(@"^(EG\d{4})", 1, ErrorMessage)
| summarize FailedEvents = sum(Count) by bin(Timestamp, 1h), ErrorCode
| render timechart
```

### Alert on new errors

To get notified when a new error is logged, save this query and create an alert from its results. The query filters on `ingestion_time()` so that records that arrive after a delay are still included. The five-minute lookback matches the default alert frequency; if you change the frequency, change the lookback to match.

```kusto
BusinessEventErrorLogs
| where ingestion_time() > ago(5m)
| project Timestamp, WorkspaceId, ItemId, ItemKind, ErrorCategory, ErrorMessage, Count
```

For more information, see [Visualize and alert on monitoring data](../fundamentals/workspace-monitoring-overview.md#visualize-and-alert-on-monitoring-data).

## Considerations and limitations

- Workspace monitoring doesn't backfill. Records are written only for errors that occur after data collection is turned on.
- Consumers that were created while workspace monitoring was turned off don't write error logs after you turn monitoring on. To include such a consumer, re-create it after monitoring is on.
- If the consumer's capacity is paused and your monitoring database runs on the same capacity, you can't query the records until the capacity resumes. To keep monitoring data available, send it to a Monitoring item in a workspace on a different capacity. For more information, see [Recommended architecture](../fundamentals/enable-workspace-monitoring.md#recommended-architecture).
- `ItemKind` uses item type names that differ from the names shown in Fabric. Filter on `ItemId`, or use `ReflexProject` for an Activator and `EventStream` for an eventstream. The `==` operator is case-sensitive.
- Monitoring data is retained for 30 days by default. To change the retention period, see [Manage retention and caching](../fundamentals/workspace-monitoring-overview.md#manage-retention-and-caching).

## Related content

- [What is workspace monitoring?](../fundamentals/workspace-monitoring-overview.md)
- [Configure workspace monitoring](../fundamentals/enable-workspace-monitoring.md)
- [Business events overview](business-events/business-events-overview.md)
- [Manage data access for business events](business-events/manage-business-events-data-access.md)
