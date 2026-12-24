---
title: Configure Settings for a Fabric Eventstream
description: Configure eventstream settings in Microsoft Fabric, including retention, event throughput, maximum event size, monitoring, sensitivity label, and endorsement.
author: AliciaLiMicrosoft
ms.author: ali
ms.reviewer: xujiang1
ms.topic: how-to
ms.date: 12/23/2026
ms.search.form: Eventstreams Overview
ai-usage: ai-assisted
---

# Configure settings for a Fabric eventstream

Use the eventstream **Settings** pane to rename an eventstream and to configure its sensitivity label, endorsement, data retention, event throughput, maximum event size, and monitoring. To change settings, you need the Contributor role or higher in the workspace. For more information, see [Roles in workspaces](../../fundamentals/roles-workspaces.md).

## Open the settings

In the eventstream, select the **Settings** (gear) icon at the left end of the **Home** toolbar.

:::image type="content" source="./media/configure-settings/settings-button.png" alt-text="Screenshot that shows the Settings gear icon at the left end of the Home toolbar in an eventstream." lightbox="./media/configure-settings/settings-button.png":::

You can also open the settings from the workspace: select **...** (More options) next to the eventstream, and then select **Settings**. For more information, see [Manage an eventstream](manage-eventstream.md).

The **Settings** pane has the following tabs:

| Tab | What you can do |
|---|---|
| About | Change the name and description. View the workspace, owner, and creation and modification details. |
| Sensitivity label | Apply a sensitivity label. |
| Endorsement | Promote or certify the eventstream. |
| Retention | Set how long events are kept, from 1 to 90 days. |
| Event throughput | Choose a Low, Medium, or High throughput level. |
| Event Size | Set the maximum event size, from 1 MB to 20 MB (preview). |
| Monitoring | Log eventstream activity to workspace monitoring. |

For schema support, such as validating and routing events with different schemas, use [schema-aware eventstreams](schema-aware-eventstreams-overview.md).

## About

On the **About** tab, you can change the eventstream's name and description. The tab also shows the workspace that contains the eventstream, the owner, who created it and when, and who last modified it and when.

:::image type="content" source="./media/configure-settings/about-tab.png" alt-text="Screenshot that shows the About tab of the eventstream Settings pane with the name, description, location, and details." lightbox="./media/configure-settings/about-tab.png":::

## Sensitivity label

On the **Sensitivity label** tab, you can apply a sensitivity label to the eventstream. For more information, see [Apply sensitivity labels to Fabric items](../../fundamentals/apply-sensitivity-labels.md).

## Endorsement

On the **Endorsement** tab, you can promote the eventstream or certify it, if you're authorized, so others can find trusted content. For more information, see [Endorsement overview](../../governance/endorsement-overview.md).

:::image type="content" source="./media/configure-settings/endorsement-tab.png" alt-text="Screenshot that shows the Endorsement tab of the eventstream Settings pane with the Promoted and Certified options." lightbox="./media/configure-settings/endorsement-tab.png":::

## Retention

For the **Retention** setting, specify how long the eventstream keeps incoming data. The default retention period is one day. Events are automatically removed when the retention period expires. If you set the retention period to one day (24 hours), the event becomes unavailable exactly 24 hours after it's accepted. You can't explicitly delete events. The maximum value for this setting is 90 days.

Retention of up to one day is included in the eventstream data traffic charge. Retention longer than one day is billed as OneLake storage. For more information, see [Capacity consumption for eventstreams](monitor-capacity-consumption.md#monitor-usage-and-storage).

:::image type="content" source="./media/configure-settings/retention-tab.png" alt-text="Screenshot that shows the Retention tab of the eventstream Settings pane with the retention period in days." lightbox="./media/configure-settings/retention-tab.png":::

> [!TIP]
> Set the retention period longer than the longest time a destination might be unavailable, for example while its capacity is paused or the destination is deactivated. Events that aren't delivered before the retention period ends are removed and can't be recovered.

## Event throughput

For the **Event throughput** setting, select the throughput level for incoming and outgoing events in your eventstream. This setting helps you scale your eventstream by optimizing performance for its sources and destinations based on the selected level. Throughput levels include:

- **Low**: < 10 MB/s
- **Medium**: 10–100 MB/s
- **High**: > 100 MB/s

The throughput level also affects capacity consumption. The eventstream processor starts at about 0.778 CU hours on Low, 2.333 on Medium, and 4.666 on High. The throughput level sets only the starting compute resources. Processing then autoscales, adjusting compute resources up or down based on actual usage. Choose the lowest level that meets your needs. For details, see [Capacity consumption for eventstreams](monitor-capacity-consumption.md#billing-meters-and-rates).

:::image type="content" source="./media/configure-settings/throughput-tab.png" alt-text="Screenshot that shows the Event throughput tab of the eventstream Settings pane with the Low, Medium, and High levels." lightbox="./media/configure-settings/throughput-tab.png":::

You can raise the throughput level, for example from Low to Medium, but you can't lower it after you apply it.

To raise the throughput level:

1. Deactivate all sources and destinations that support pause and resume. For the list, see [Pause and resume data streams](pause-resume-data-streams.md#activating-or-deactivating-a-node-using-the-switch-toggle). If no node supports pause and resume, skip this step.
1. On the **Event throughput** tab, select the new level, and then select **Apply**.
1. Activate the sources and destinations again.

> [!NOTE]
> Nodes that don't support pause and resume can stay active during the update. If you use a custom endpoint, a higher throughput level increases the partition count, so you might need to update your client.

### Throughput limits by source and destination

Here's how different sources and destinations perform at each throughput level.

> [!NOTE]
> The throughput upper limits listed here are based on the results from lab testing under specific configurations. Results might vary with different configurations.

#### Azure Event Hubs source (Basic features mode)

For Azure Event Hubs sources (basic features mode), throughput depends on both the selected throughput level and the number of partitions. When the partition count is less than four, throughput is limited by the partition count, regardless of the selected throughput level. The throughput upper limits are as follows:

| Partition Count | Approximate Throughput (up-to) |
|-----------------|-----------------|
| 1               | 9 MB/s            |
| 3               | 10 MB/s           |

The Low, Medium, and High levels correspond to 4, 16, and 32 partitions.

#### Streaming connector sources

Streaming connector throughput depends on whether the source is partitioned.

For sources with partitions, such as Confluent Cloud for Apache Kafka, AWS Kinesis, and similar services, you can choose from the following throughput levels:
- **Low**: < 10 MB/s
- **Medium**: 10–100 MB/s
- **High**: > 100 MB/s

For non-partitioned sources, such as database CDC sources, throughput is up to **30 MB/s**.

[!INCLUDE [streaming-connector-vnet-supported-sources](./includes/streaming-connector-virtual-network-supported-sources.md)]

#### Other eventstream sources and destinations

The following table shows the approximate throughput upper limit for custom endpoint sources and different destinations, based on internal lab testing.

| Node                       |  Type        | Throughput level | Approximate throughput (up to)   |
|----------------------------|--------------|------------------|-----------------------|
| **Custom Endpoint**        | Source / Destination      | Low              | 100 MB/s             |
|                            |              | Medium           | 150 MB/s             |
|                            |              | High             | 200 MB/s             |
| **Lakehouse**              | Destination  | Low              | 40 MB/s              |
|                            |              | Medium           | 120 MB/s             |
|                            |              | High             | 200 MB/s             |
| **Eventhouse (Direct Ingestion)** | Destination | Low       | 10 MB/s              |
|                            |              | Medium           | 50 MB/s              |
|                            |              | High             | 100 MB/s             |
| **Eventhouse (Event processing before ingestion)** | Destination | Low       | 20 MB/s              |
|                            |              | Medium           | 100 MB/s             |
|                            |              | High             | 200 MB/s             |

>[!NOTE]
> The throughput data was tested under the specific conditions described in the following list. Results might vary with different configurations.
>- The source event sender, consumer, and Eventstream are in the same data center to ensure that network throughput isn't a bottleneck.
>- Events are in JSON format, each 1 KB in size. Events batch in groups of 100 before being sent or received.
>- The test setup followed a 'One Source → One Eventstream → One Destination' structure. No processing operators were applied before data routed the Lakehouse or Eventhouse (using 'Event processing before ingestion' option) destinations. Eventhouse received data in batch mode.

## Event size

On the **Event Size** tab, set the maximum size for a single event that the eventstream accepts. The default size is 5 MB, and you can set a value from 1 MB to 20 MB. This limit applies to events from all sources, including change records from CDC sources. This feature is in preview.

:::image type="content" source="./media/configure-settings/event-size-tab.png" alt-text="Screenshot that shows the Event Size tab of the eventstream Settings pane with the maximum event size slider." lightbox="./media/configure-settings/event-size-tab.png":::

## Monitoring

Eventstream monitoring uses two settings. First, enable workspace monitoring for the workspace. For more information, see [Enable workspace monitoring](enable-fabric-workspace-monitoring.md). Then, on the eventstream's **Monitoring** tab, use **Log Eventstream activity** to choose whether this eventstream sends its metrics.

When **Log Eventstream activity** is on, the eventstream continuously sends performance and error metrics to the monitoring KQL database in your workspace's monitoring Eventhouse. You can query this data to diagnose issues and track performance. Because the eventstream continuously sends metrics, logging adds capacity consumption to the monitoring Eventhouse. Turn the setting off for any eventstream you don't need to monitor. For more information, see [Eventstream workspace monitoring](fabric-workspace-monitoring.md).

:::image type="content" source="./media/configure-settings/monitoring-tab.png" alt-text="Screenshot that shows the Monitoring tab of the eventstream Settings pane with the Log Eventstream activity setting." lightbox="./media/configure-settings/monitoring-tab.png":::

## Related content

- [Add and manage eventstream sources](add-manage-eventstream-sources.md)
- [Add and manage eventstream destinations](add-manage-eventstream-destinations.md)
- [Manage an eventstream](manage-eventstream.md)
- [Pause and resume data streams](pause-resume-data-streams.md)
- [Capacity consumption for eventstreams](monitor-capacity-consumption.md)
- [Eventstream workspace monitoring](fabric-workspace-monitoring.md)
