---
title: Monitor deployment plan changes with workspace monitoring
description: Use workspace monitoring to inspect deployment plan change logs, understand structural changes, and query a plan's recorded history with KQL.
ms.topic: how-to
ms.date: 12/02/2026
ms.search.form: Deployment plan
---

# Monitor deployment plan changes with workspace monitoring

Use workspace monitoring to review deployment plan changes in the `DeploymentPlanChanges` table. Query the logs to identify the affected plan, inspect structural changes, and review recorded activity over time.

These logs describe changes to the deployment plan item, not the execution of a deployment that uses it. They don't report item deployment results or pre-deploy and post-deploy action results.

## Prerequisites

- [Configure workspace monitoring](../../fundamentals/enable-workspace-monitoring.md) for the workspace that contains your deployment plans, and turn on data collection.
- Have permission to query the destination monitoring KQL database. Workspace Contributors can query it; other users can receive [shared access](../../fundamentals/enable-workspace-monitoring.md#share-the-monitoring-item).

## Access monitoring data

Open the destination monitoring item and the monitoring KQL database for the source workspace. Select `DeploymentPlanChanges`, and select **Query data**.

Collection doesn't backfill earlier activity. Allow time for ingestion after generating plan activity. The table might not appear until a deployment plan generates telemetry.

## DeploymentPlanChanges table

The table contains the following columns. Fields aren't guaranteed to be populated in every record.

| Column | Type | Description |
| --- | --- | --- |
| `Timestamp` | `datetime` | The date and time (UTC) when the event was recorded. |
| `OperationName` | `string` | Name of the lifecycle operation associated with the record. |
| `ItemId` | `string` | Identifier of the deployment plan item. |
| `ItemKind` | `string` | Fabric item type. |
| `ItemName` | `string` | Display name of the deployment plan. |
| `WorkspaceId` | `string` | Identifier of the workspace that contains the plan. |
| `WorkspaceName` | `string` | Display name of the source workspace, when populated. |
| `CapacityId` | `string` | Capacity identifier. |
| `CapacityName` | `string` | Capacity display name, when populated. |
| `CorrelationId` | `string` | Correlation information, when populated. |
| `OperationId` | `string` | Identifier generated for the recorded plan lifecycle operation. This isn't the identifier of a deployment that uses the plan. |
| `Identity` | `dynamic` | Identity information associated with the change, when available. |
| `CustomerTenantId` | `string` | Tenant identifier. |
| `DurationMs` | `long` | Operation duration in milliseconds, when populated. |
| `Status` | `string` | Reported change telemetry status, such as `Succeeded` or `ChangeCalculationFailure`. This isn't a deployment run status. |
| `Level` | `string` | Event level, when populated. |
| `Region` | `string` | Azure region, when populated. |
| `WorkspaceMonitoringTableName` | `string` | Name of the monitoring table associated with the record: `DeploymentPlanChanges`. |
| `OperationStartTime` | `datetime` | The date and time (UTC) when the lifecycle operation began, when populated. |
| `OperationEndTime` | `datetime` | The date and time (UTC) when the event producer completed processing the change, when populated. |
| `DeploymentPlanChangeCategory` | `string` | Category of the recorded lifecycle or definition change. |
| `DeploymentPlanChangeDetails` | `dynamic` | JSON details of the structural changes, or diagnostic information when change calculation fails. |

### Interpret change details

For structural changes, `DeploymentPlanChangeDetails` can include a `groupsChanges` array. Each entry identifies a deployment group by `groupName` and describes its `change`. Added or removed entries identify the affected group or action. They don't contain a full definition snapshot.

Change kinds include `added`, `removed`, `updated`, `renamed`, and `renamedAndUpdated`. Group renames include the current `groupName` and the previous `originalName`. An action rename appears as a removal and an addition.

Updated groups can include the following details:

| Field | Description |
| --- | --- |
| `logicalIdFrom`, `logicalIdTo` | Previous and new logical identifiers when the group's target changes. |
| `groupDependenciesChanges` | Changed group dependencies, identified by `name` and `change`. A renamed dependency uses the current name. |
| `preActionsChanges`, `postActionsChanges` | Changed actions in the corresponding phase, identified by `name` and `change`. |
| `optionsChanges` | Changed options, identified by `name` and `change`, without option values. |

An updated action can contain `actionDependenciesChanges` and `deploymentPlanJobChange`. Job changes can identify changes to the job type or target through `typeFrom`, `typeTo`, `itemIdFrom`, `itemIdTo`, `logicalIdFrom`, and `logicalIdTo`.

The job's `executionDataChange` reports a change kind without the execution contents. Its `parametersChanges` entries identify changed parameters by `name` and `change`, without parameter values. Unchanged optional fields are omitted.

For example, the following illustrative details show a group rename accompanied by an updated option:

```json
{
  "groupsChanges": [
    {
      "groupName": "sales-model",
      "change": "renamedAndUpdated",
      "originalName": "reporting-model",
      "optionsChanges": [
        {
          "name": "<option-name>",
          "change": "updated"
        }
      ]
    }
  ]
}
```

Changing only the order of groups, actions, or dependency lists doesn't produce a structural change. Moving an action between pre-deploy and post-deploy phases appears as a removal and an addition.

If `Status` is `ChangeCalculationFailure`, inspect `changeCalculationError` in the details. Don't interpret a missing structural delta as proof that the plan didn't change.

## Sample queries

Run these queries in the monitoring KQL database. Adjust the time range to match your investigation.

### Review recent changes

```kusto
DeploymentPlanChanges
| where Timestamp >= ago(24h)
| project Timestamp, OperationName, ItemName, ItemId, Status,
    DeploymentPlanChangeCategory, Identity, OperationId
| order by Timestamp desc
```

### Review a plan's change history

Replace `<deployment-plan-item-id>` with the plan's item ID. Filtering by ID avoids ambiguity when plans share a name or are renamed.

```kusto
let TargetItemId = "<deployment-plan-item-id>";
DeploymentPlanChanges
| where Timestamp >= ago(30d)
| where ItemId == TargetItemId
| project Timestamp, OperationName, Status, Identity,
    DeploymentPlanChangeCategory, DeploymentPlanChangeDetails, OperationId
| order by Timestamp asc
```

### Inspect changed groups and actions

This query returns one row per changed group. Action and option changes remain in arrays within that row. Records without `groupsChanges` don't appear in these results.

```kusto
DeploymentPlanChanges
| where Timestamp >= ago(7d)
| mv-expand GroupChange = DeploymentPlanChangeDetails.groupsChanges
| project Timestamp, ItemId, ItemName,
    GroupName = tostring(GroupChange.groupName),
    Change = tostring(GroupChange.change),
    OriginalName = tostring(GroupChange.originalName),
    PreActions = GroupChange.preActionsChanges,
    PostActions = GroupChange.postActionsChanges,
    Options = GroupChange.optionsChanges,
    OperationId
| order by Timestamp desc
```

### Investigate change calculation failures

These records indicate a problem reporting the change details. They don't indicate that a deployment run failed.

```kusto
DeploymentPlanChanges
| where Timestamp >= ago(7d)
| where Status == "ChangeCalculationFailure"
| project Timestamp, ItemId, ItemName, OperationName,
    Error = tostring(DeploymentPlanChangeDetails.changeCalculationError),
    OperationId
| order by Timestamp desc
```

## Considerations and limitations

- Logs cover collected activity, not a complete inventory or lifetime audit history of deployment plans.
- Change details describe differences, not a restorable copy of the plan. Use Git to version the plan definition.
- Don't use these records to infer which plan a deployment used or whether that deployment succeeded.
- Identity information might be unavailable for some lifecycle operations.
- Group, action, option, and parameter names can contain customer-provided information. Limit access to monitoring data to authorized users.
- Retention is 30 days by default and is configurable. See [Manage retention and caching](../../fundamentals/workspace-monitoring-overview.md#manage-retention-and-caching).
- If data is missing, verify collection and the source workspace's database, then follow [workspace monitoring troubleshooting](../../fundamentals/enable-workspace-monitoring.md#troubleshooting).

## Related content

- [Workspace monitoring overview](../../fundamentals/workspace-monitoring-overview.md)
- [What is a deployment plan?](deployment-plan-overview.md)
- [Create a deployment plan](how-to-create-deployment-plan.md)
- [Troubleshoot deployment plans](deployment-plan-troubleshoot.md)
