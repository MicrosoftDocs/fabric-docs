---
title: Microsoft Fabric Eventstreams Capacity Consumption
description: Learn how to monitor capacity consumption for Microsoft Fabric eventstreams.
ms.reviewer: xujiang1
ms.topic: concept-article
ms.date: 12/22/2026
author: AliciaLiMicrosoft
ms.author: ali
ai-usage: ai-assisted
ms.search.form: Monitor eventstreams capacity consumption
---

# Capacity consumption for Microsoft Fabric eventstreams

This article explains how Microsoft Fabric eventstreams usage is billed and reported.

Microsoft Fabric eventstreams can operate with the smallest F capacity.

## When charges apply

> [!IMPORTANT]
> Eventstream flat, data traffic, and processor charges apply only when the eventstream ingests or processes data. If no data flows in or out for more than two hours, these three meters don't incur charges.

<a name="operation-types"></a>

## Billing meters and rates

Five operation types define eventstream usage. The following table provides information about eventstream operations shown in the [Microsoft Fabric Capacity Metrics app](../../enterprise/metrics-app.md) and their Fabric consumption rates.

| Operation in Capacity Metrics app | Description | Operation unit of measure | Fabric consumption rate |
| --------------------------------- | ----------- | ------------------------- | ----------------------- |
| **Eventstream Per Hour** <sup>1</sup> | Flat charge | Per hour | 0.222 capacity unit (CU) hours |
| **Eventstream Data Traffic Per GB** | Data ingress and egress volume in default and derived streams <br/> (includes 24-hour retention) | Per gigabyte | 0.342 CU hours |
| **Eventstream Processor Per Hour** | Computing resources that the processor consumes | Per hour | Starts at 0.778 CU hours and autoscales <sup>2</sup> per throughput |
| **Eventstream Connectors Per vCore Hour** | Computing resources that the connectors consume | Per hour | 0.611 CU hours per vCore <sup>3</sup> |
| **Eventstream Custom Stream Connector Per vCore Hour** | Computing resources that a running Custom Stream Connector consumes | Per hour | 2.2607 CU hours per vCore <sup>4</sup> |

<sup>1</sup> **Eventstream Per Hour** is charged only when it's active (that is, events are flowing in or out). If no traffic flowed in or out for the past two hours, no charges apply.

<sup>2</sup> For **Eventstream Processor Per Hour**, the CU consumption rate of the eventstream processor is correlated to the throughput of event traffic, the complexity of the event processing logic, and the partition count of input data:

- By setting **Event throughput setting** to **Low**, the processor's CU consumption rate starts at one-third base rate (0.778 CU hours) and autoscales within two-thirds base rate (1.555 CU hours), one base rate (2.333 CU hours), two base rates (4.666 CU hours), and four base rates (9.332 CU hours).
- By setting **Event throughput setting** to **Medium**, the processor's CU consumption rate starts at one base rate (2.333 CU hours) and autoscales within multiple possible base rates.
- By setting **Event throughput setting** to **High**, the processor's CU consumption rate starts at two base rates (4.666 CU hours) and autoscales within multiple possible base rates.

<sup>3</sup> For **Eventstream Connectors Per vCore Hour**:

- The CU consumption of built-in eventstream connectors charges for computing resources when pulling real-time data from sources. It excludes Azure Event Hubs, Azure IoT Hub, custom endpoints, and Custom Stream Connectors. Data from Azure Event Hubs and Azure IoT Hub is pulled via the eventstream processor.
- Connector autoscaling isn't available, so each connector source uses one vCore.

<sup>4</sup> **Eventstream Custom Stream Connector Per vCore Hour** is charged for each vCore while the [Custom Stream Connector](custom-connector-overview.md) is running. The consumption rate is 2.2607 CU hours per vCore hour.

## Worked examples

Both examples assume that the eventstream runs continuously for 24 hours and that the default stream has 1 GB of ingress and 1 GB of egress over that period. The calculations cover Eventstream capacity consumption only. They exclude destination capacity consumption and separately billed OneLake storage.

### Example 1: Custom endpoint to Eventhouse with direct ingestion

A custom endpoint sends 1 GB to the default stream. Eventhouse reads that 1 GB using direct ingestion. No Eventstream processor or built-in connector charge applies in this example.

![Diagram that shows a custom endpoint sending 1 GB per day to the default stream, which sends 1 GB per day to an eventhouse through direct ingestion.](media/monitor-capacity-consumption/capacity-direct-ingestion-example.png)

### Example 2: Built-in connector and one SQL operator

A built-in connector sends 1 GB to the default stream. The default stream sends 1 GB to a single SQL operator, which routes events to two destinations. This example assumes one connector vCore and one processor running at the **Low** starting rate without autoscaling.

![Diagram that shows a built-in connector sending 1 GB per day to the default stream, which sends 1 GB per day to a SQL operator that routes events to two destinations.](media/monitor-capacity-consumption/capacity-content-routing-example.png)

The following table shows the daily capacity consumption for each example:

| Eventstream meter | Example 1: Direct ingestion | Example 2: SQL routing |
| --- | ---: | ---: |
| Flat | 24 × 0.222 = 5.328 CU-hours | 24 × 0.222 = 5.328 CU-hours |
| Data traffic | (1 + 1) × 0.342 = 0.684 CU-hours | (1 + 1) × 0.342 = 0.684 CU-hours |
| Processor | 0 CU-hours | 24 × 0.778 = 18.672 CU-hours |
| Built-in connector | 0 CU-hours | 24 × 1 vCore × 0.611 = 14.664 CU-hours |
| **Total per day** | **6.012 CU-hours** | **39.348 CU-hours** |

<a name="storage-billing"></a>
<a name="monitoring-onelake-storage"></a>

## Monitor usage and storage

Retention of events in Microsoft Fabric eventstreams is billed separately from your Microsoft Fabric or Power BI premium capacity units.

*OneLake storage* is standard storage that's used to persist and store all data. When you set the retention setting for more than one day (that is, 24 hours), you incur charges according to OneLake storage. See details of OneLake storage per month on the [Microsoft Fabric pricing](https://azure.microsoft.com/pricing/details/microsoft-fabric/) page.

The [Microsoft Fabric Capacity Metrics app](../../enterprise/metrics-app.md) allows any capacity administrator to monitor OneLake storage. For more information, see [Understand the metrics app storage page](../../enterprise/metrics-app-storage-page.md).

## Reduce capacity consumption

- Choose the lowest [event throughput level](configure-settings.md#event-throughput-setting) that meets your needs. The processor starts at a higher base rate on Medium and High.
- Connector sources are charged per connector vCore while they run, and the processor is charged per processing vCore while data flows. Deactivate sources and destinations you don't need, or delete unused eventstreams.
- Reduce event volume early. Filter or aggregate events in the eventstream before you send them to Activator. For more information, see [Reduce cost of Activator rules by applying filters](../data-activator/reduce-cost-rules-apply-filters.md).
- Use the [Capacity Metrics app](../../enterprise/metrics-app.md) to find which eventstream and which operation uses the most CU.

<a name="ability-to-pause-and-resume-capacity"></a>

## Pause and resume capacity

You can pause and resume your capacity in Microsoft Fabric. When your capacity isn't operational, pause it to save costs for your organization. Later, when you want to resume work on your capacity, reactivate it.

The following table describes what happens to an eventstream when you pause or resume a capacity.

| Eventstream status | Capacity is paused | Capacity is resumed |
| --- | -------------- | -------------- |
| Active | All eventstream sources and destinations are paused. Data ingestion stops within 1 to 2 minutes. <p>If your destination nodes are in a different capacity that isn't paused, those destination nodes are also paused.</p> | All eventstream sources and destinations resume data ingestion automatically, followed by the data flowing into the rest of the eventstream. If a node stays inactive, activate it. See [Pause and resume data streams](pause-resume-data-streams.md). |
| Inactive | No effect. | No effect. The eventstream has to be resumed or activated manually. |

> [!IMPORTANT]
> While a capacity is paused, events wait in the eventstream only for the [retention period](configure-settings.md#retention-setting). If the capacity stays paused longer than the retention period, events older than that period are removed and aren't delivered when you resume. Increase retention before a planned pause, or keep the destination capacity running.

For more information, see the following articles:

- [Monitor a paused capacity](../../enterprise/monitor-paused-capacity.md)
- [Pause and resume your capacity](../../enterprise/pause-resume.md)

## Capacity throttling

When a capacity is overloaded, Fabric throttles it. For how throttling works, see [The Fabric throttling policy](../../enterprise/throttling.md). While the capacity is throttled, you might not be able to edit or activate eventstream nodes.

<a name="changes-to-the-microsoft-fabric-workload-consumption-rate"></a>

## Rate changes

Consumption rates are subject to change at any time. Microsoft uses reasonable efforts to provide notice via email or in-product notifications.

Changes are effective on the date stated in Microsoft release notes or the Microsoft Fabric blog. If any change to a Microsoft Fabric workload consumption rate materially increases the capacity units required to use a particular workload, you can use the cancellation options available for the chosen payment method.

## Related content

- [Install the Microsoft Fabric Capacity Metrics app](/power-bi/enterprise/service-premium-install-app)
- [What is the Microsoft Fabric Capacity Metrics app?](/power-bi/enterprise/service-premium-metrics-app)
