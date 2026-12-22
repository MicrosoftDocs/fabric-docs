---
title: Dataflow Gen2 refresh
description: Explanation of what a dataflow refresh is, including on-demand and scheduled refresh.
ms.reviewer: jeluitwi
ms.topic: concept-article #Required; leave this attribute/value as-is.
ms.date: 11/02/2026
ms.custom: dataflows
ai-usage: ai-assisted
---

# Dataflow refresh

Dataflows enable you to connect to, transform, combine, and load data to storage for downstream consumption. A key element in dataflows is the refresh process, which applies the transformation steps defined during authoring to extract, transform, and load data to the target storage.

:::image type="content" source="media/concept-dataflow-refresh/simple-dataflow.png" alt-text="Screenshot showing a sample dataflow.":::

A dataflow refresh can be triggered in one of two ways, either on-demand or by setting up a refresh schedule. A scheduled refresh is run based on the specific days and times you specify.

> [!NOTE]
> If at least one query of a Dataflow Gen2 is configured to use a gateway, then all queries of this dataflow will use that gateway for data movement. 

## Prerequisites

Here are the prerequisites for refreshing a dataflow:

- [Quickstart: Quickstart: Create your first dataflow to get and transform data](create-first-dataflow-gen2.md)
- The user or service principal that executes the refresh must have **Member** or **Admin** access to the workspace containing the dataflow and permission to use every connection referenced by the dataflow, including source and destination connections.
- Workspace access doesn't grant permission to use connection credentials. For service principal setup, see [Required permissions](service-principals.md#required-permissions).

## On-demand refresh

To refresh a dataflow on-demand, select **Refresh** icon found in workspace list or lineage views.

:::image type="content" source="media/concept-dataflow-refresh/refresh-dataflow-now.png" alt-text="Screenshot showing where to select refresh in the workspace list view.":::

There are other ways an on-demand dataflow refresh can be triggered. When a dataflow publish completes successfully, an on-demand refresh is started. On-demand refresh can also be triggered via [a pipeline that contains a dataflow activity](dataflow-activity.md).

### Refresh by using a service principal

Dataflow Gen2 with CI/CD and Git integration supports refresh triggered by a service principal (SPN) through Fabric REST APIs. Grant the executing service principal access to both the workspace containing the dataflow and all connections used by the dataflow. These requirements also apply when the dataflow runs through a pipeline.

SPN-triggered refreshes use standard compute, not fast copy. Service principal-triggered refresh through an on-premises data gateway requires the September 2026 release (version **3000.334**) or later. For setup, availability, and limitations, see [Refresh Dataflow Gen2 by using a service principal](service-principals.md#refresh-dataflow-gen2-by-using-a-service-principal).

## Scheduled refresh

To automatically refresh a dataflow on a schedule, select **Scheduled Refresh** icon found in workspace list view:

:::image type="content" source="media/concept-dataflow-refresh/schedule-dataflow-refresh.png" alt-text="Screenshot showing where to select scheduled refresh in the workspace list view.":::

The refresh section is where you can define the frequency and time slots to refresh a dataflow, up to 48 times per day. The following screenshot shows a daily refresh schedule on a 12 hour interval.

:::image type="content" source="media/concept-dataflow-refresh/configure-dataflow-refresh-schedule.png" alt-text="Screenshot showing example of a 12 hour daily schedule refresh setting.":::

> [!IMPORTANT]
> For schedules managed by the Fabric job scheduler, taking over a Dataflow Gen2 doesn't update the authentication context of existing schedules. If scheduled refresh fails after takeover while on-demand refresh succeeds, see [Scheduled refresh fails after takeover](#scheduled-refresh-fails-after-takeover).

## Cancel refresh

Cancel dataflow refresh is useful when you want to stop a refresh during peak time, if a capacity is nearing its limits, or if refresh is taking longer than expected. Use the refresh cancellation feature to stop refreshing dataflows.

To cancel a dataflow refresh, select **Cancel** icon found in workspace list or lineage views for a dataflow with in-progress refresh.

:::image type="content" source="media/concept-dataflow-refresh/cancel-dataflow-refresh.png" alt-text="Screenshot showing where to configure dataflow refresh schedule in the dataflow settings page.":::

Once a dataflow refresh is canceled, the dataflow's refresh history status is updated to reflect cancellation status:

:::image type="content" source="media/concept-dataflow-refresh/canceled-dataflow-refresh-history.png" alt-text="Screenshot showing the dataflows refresh history view for a canceled dataflow refresh.":::

## Refresh limitations

For dataflow refreshes, a couple of limitations are in place:

1. Each dataflow is allowed up to 300 refreshes per 24-hour rolling window. If this limit is exceeded, an error may appear in the refresh history, and refreshes will resume once usage drops below the threshold. For non-CI/CD Dataflows Gen2, the limit is 150 refreshes per 24-hour rolling window.
2. In addition to the per-dataflow limits, system-level throttling may apply to protect overall service stability. This means that while 300 refreshes spread across 24 hours is acceptable, attempting 300 refreshes within a short burst (e.g., 60 seconds) may trigger throttling and result in rejected requests. These protections are in place to ensure system reliability.
3. If your scheduled dataflow refresh fails consecutively, we pause your dataflow refresh schedule and send the owner of the dataflow an email. The following rules apply in this case:
   - 72 hours (3 days)
     - 100% failure rate over 72 hours
     - Minimum of 6 refreshes (2 refreshes a day)
   - 168 hours (1 week)
     - 100% failure rate over 168 hours
     - Minimum of 5 refreshes (1 refresh a day)
4. A single evaluation of a query has a limit of 8 hours.
5. Total refresh time of a single refresh of a dataflow is limited to a max of 24 hours.
6. Per dataflow you can have a maximum of 50 staged queries, or queries with output destination, or combination of both. 

### Refresh cancellation implications to output data

A dataflow refresh can be stopped via cancel refresh feature or if a failure occurred during processing of the dataflow's queries. Different outcomes can be observed depending on the type of destination and when refresh was stopped. Here are the possible outcomes, for the two types of data destination for a query:

- Query is loading data to staging: Data from the last successful refresh is available.
- Query is loading data to a data destination: Data written up to the point of cancellation is available.

Not all queries in a dataflow are processed at the same time, for example, if a dataflow contains many queries or some queries depend on others. If a refresh is canceled before evaluation of a query that loads data to a destination began, there's no change to data in that query's destination.

## Troubleshoot refresh failures

Use the dataflow's [refresh history](dataflows-gen2-monitor.md) to identify the failure and follow the relevant guidance.

### Gateway-related refresh failures

If you experience refresh issues and the dataflow uses an on-premises data gateway, ensure the gateway is updated to the latest version. Ask your gateway administrator to follow [Update an on-premises data gateway](/data-integration/gateway/service-gateway-update), including updating all members if you use a gateway cluster.

Retry the refresh after updating. For service principal-triggered refreshes, see [Troubleshoot gateway-based refresh](service-principals.md#troubleshoot-gateway-based-refresh).

### Missing connection permissions or credentials

If a refresh fails with a credentials or authorization error, check that the identity executing the refresh has permission to use every source and destination connection. Being a workspace member or the identity that starts a pipeline doesn't automatically grant access to these connections.

Ask a connection owner to grant the executing identity access through **Manage connections and gateways** > **Manage users**. Also check that each connection's stored credentials are valid and have the required permissions on the data source or destination. For service principals, follow the [required permissions](service-principals.md#required-permissions).

An API response of `202 Accepted` doesn't confirm that the refresh succeeded or that all connection permissions are present. Review the dataflow's [refresh history](dataflows-gen2-monitor.md) for the outcome and error details.

### Insufficient permissions for staging artifacts

If a refresh fails with the error "The dataflow refresh failed due to insufficient permissions for accessing staging artifacts," it means the user who created the first dataflow in the workspace hasn't signed in to Fabric for more than 90 days or has left the organization. To resolve the issue, the user mentioned in the error message should sign in to Fabric. If the user has left the organization, [open a support ticket](/power-bi/support/service-support-options).

### Scheduled refresh fails after takeover

After you take over a Dataflow Gen2, an on-demand refresh might succeed while an existing scheduled refresh fails with an error indicating that data source credentials are missing or invalid.

For schedules managed by the Fabric job scheduler, dataflow ownership, schedule ownership, and connection access are separate. Taking over the dataflow doesn't transfer ownership of existing schedules or update their authentication context. A schedule can continue to submit runs as the previous user. The credential error alone doesn't explain this difference, and a successful on-demand refresh doesn't confirm that the schedule can run successfully.

To troubleshoot this scenario:

1. Sign in as the current dataflow owner. Confirm that you can refresh the dataflow on demand and have access to the workspace and the connections used by the dataflow.
1. Open the failed scheduled run in the **Monitoring hub** and note **Submitted by** and the run's identifiers.
1. Identify the schedule that triggered the failed run before changing it. If the dataflow has multiple schedules, use the failed run's job instance ID (`id` in [List Item Job Instances](/rest/api/fabric/core/job-scheduler/list-item-job-instances)) to find its `JobInstanceId` record in [item job event logs](../fundamentals/item-job-event-logs.md). Match that record's `JobDefinitionObjectId` to the schedule `id` returned by [List Item Schedules](/rest/api/fabric/core/job-scheduler/list-item-schedules). This process requires workspace monitoring logs collected for that run. If you can't identify the schedule unambiguously, contact support before deleting any schedule. Don't identify a schedule from the submitter or timing alone.
1. Determine who should own the identified schedule and compare that identity with **Submitted by** on the failed run. The intended schedule owner can differ from the current dataflow owner, and might still be the previous dataflow owner. If the submitter already matches the intended schedule owner, investigate the run's error details and connection permissions instead of recreating the schedule.
1. Only if the submitter differs from the intended schedule owner, record the affected schedule's configuration, including its frequency, time zone, start and end times, and any parameter values. Sign in as the intended schedule owner and confirm that this user has the required workspace permissions and access to all connections used by the dataflow. Remove only the identified schedule and create its replacement with the recorded configuration. Record the replacement's schedule ID.
1. After recreating the schedule, verify a run triggered by that replacement. If multiple schedules exist, match the verification run's `JobDefinitionObjectId` to the replacement's schedule ID using the same log correlation. Confirm that the run succeeds and that **Submitted by** shows the intended user. An on-demand refresh or a run from another schedule doesn't verify the replacement. If you can't establish which schedule triggered the run, don't treat it as confirmation that the issue is resolved.

If the schedule already submits runs as the intended user, or the failure continues after you recreate it, review the run's error details and connection permissions. If you need help, [contact support](/power-bi/support/service-support-options) with the failed run's timestamp, Activity ID, and Request ID.

For more information, see [Schedule ownership and item takeover](../fundamentals/job-scheduler.md#schedule-ownership-and-item-takeover).

## Related content

- [View refresh history and monitor your dataflows](dataflows-gen2-monitor.md)
