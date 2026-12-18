---
title: Eventhouse and KQL Database Consumption
description: Learn how eventhouses and KQL databases consume capacity units in Real-Time Intelligence.
ms.reviewer: bwatts
ms.topic: concept-article
ms.subservice: rti-eventhouse
ms.custom:
ms.date: 05/24/2026
ms.search.form: Eventhouse,KQL Database, Overview
ai-usage: ai-assisted
---
# Eventhouse and KQL Database consumption

[Eventhouses](create-eventhouse.md) and [KQL databases](create-database.md) operate on a fully managed engine. With an Eventhouse or KQL database, you can expect available compute for your analytics within 5 to 10 seconds. The compute resources grow with your data analytic needs. This article explains compute usage reporting of the KQL databases in Microsoft Fabric, including [Eventhouse UpTime](#eventhouse-uptime) and [storage](#monitor-onelake-storage).

When you use a Fabric capacity, your usage charges appear in the Azure portal under your subscription in [Microsoft Cost Management](/azure/cost-management-billing/cost-management-billing-overview). To understand your Fabric billing, visit [Understand your Azure bill on a Fabric capacity](../enterprise/azure-billing.md).

> [!IMPORTANT]
> **Changes to Microsoft Fabric Workload Consumption Rate**
>
> Consumption rates are subject to change at any time. Microsoft makes reasonable efforts to provide notice via email or through in-product notification. Changes shall be effective on the date stated in [Microsoft's Release Notes](/fabric/release-plan) or [Microsoft Fabric Blog](https://blog.fabric.microsoft.com/blog/). If any change to a Microsoft Fabric Workload Consumption Rate materially increases the Capacity Units (CU) required to use a particular workload, customers can use the cancellation options available for the chosen payment method.  

## Capacity

Based on the Capacity Stock Keeping Unit (SKU) that was purchased in Fabric, you're entitled to a set of Capacity Units (CUs) that are shared across all Fabric workloads. For more information on licenses supported, see [Microsoft Fabric licenses](../enterprise/licenses.md).

Capacity is a dedicated set of resources that's available at a given time to be used. Capacity defines the ability of a resource to perform an activity or to produce output. Different resources consume CUs at different times. The amount of capacity that used by a KQL database is based on the **Eventhouse UpTime** operation.

### Scheduled minimum capacity (Capacity Scheduler)

Eventhouse supports a 7-day recurring schedule in 60-minute blocks where you can set a minimum capacity per block or no minimum, while autoscale remains enabled. This aligns guaranteed capacity with your workload patterns—for example, ensuring higher baseline compute during peak business hours and allowing the eventhouse to scale freely during quieter periods. When a minimum is set for a time window, Eventhouse UpTime reflects at least the scheduled baseline for the duration of that window. For more information, see [Configure Capacity Scheduler](eventhouse-smart-capacity-control.md#schedule-minimum-capacity).

## Throttling

When capacity limits are reached, the eventhouse applies throttling to protect system stability. There are three levels of throttling:

- **Proactive** – queries are throttled, but data ingestion continues normally.
- **Reactive** – both ingestion and queries are paused, but no data is lost.
- **Extreme reactive** – ingestion and queries are paused, data is held for a period, but data might be lost after a certain period.

When an eventhouse enters proactive, capacity is reduced to maintain availability for an extended period for modest actions (proactive and reactive), maintaining eventhouse availability with reduced performance.

Configuring scheduled minimum capacity can reduce the likelihood of proactive or reactive throttling during anticipated peaks by ensuring a baseline compute is available. However, throttling can still occur if actual demand exceeds the scheduled baseline and available capacity.

## Workspace-level surge protection

Surge protection now includes workspace-level controls that provide more granular management of compute usage across your organization. This update helps you better control capacity utilization and prioritize critical workloads.

### Key enhancements

**Per-workspace CU consumption thresholds**: You can define a compute unit (CU) consumption threshold for individual workspaces, as a percentage of overall capacity utilization. These thresholds are set over a rolling 24-hour period.

**Automatic blocking**: A workspace is placed in a blocked state automatically When the workspace exceeds its threshold. The workspace rejects new operations until its usage drops below the threshold or until you manually remove the block.

**Mission critical mode**: You can designate high-priority workspaces as mission critical, which exempts them from surge protection rules and effectively prioritizes them over other workspaces. This mode can also be used to remove an active blocked state.

For information on Fabric capcity-level surge protection, see [Surge protection](../enterprise/surge-protection.md).

## Eventhouse UpTime

**Eventhouse UpTime for an eventhouse** is the number of seconds that your eventhouse is active in relation to the number of virtual cores used by your eventhouse. An autoscale mechanism is used to determine the size of your eventhouse. This mechanism ensures cost and performance optimization based on your usage pattern. An eventhouse with multiple KQL databases attached to it only shows Eventhouse UpTime for the eventhouse item. You don't see usage for the KQL database subitem.

> For example, an eventhouse with 4 KQL databases using 4 virtual cores that is active for 30 seconds will use 120 seconds of Capacity Units.

**Eventhouse UpTime for a KQL database** is the number of seconds that your KQL database is active in relation to the number of virtual cores used by your database. An autoscale mechanism is used to determine the size of your KQL database. This mechanism ensures cost and performance optimization based on your usage pattern.

> For example, a database using 4 virtual cores that is active for 30 seconds will use 120 seconds of Capacity Units.

> [!NOTE]
> If your KQL database is a subitem of an eventhouse, the Eventhouse UpTime is reflected in the eventhouse item and the database item isn't shown in the list.

When scheduled minimum capacity is configured, UpTime accrues at least at the scheduled baseline for the duration of scheduled windows. Outside scheduled windows, UpTime reflects elastic usage driven by autoscale. This distinction helps you interpret consumption reports accurately.

### Monitor Eventhouse UpTime

You can monitor **Eventhouse UpTime** with the [Microsoft Fabric Capacity Metric app](../enterprise/metrics-app.md). Learn how to understand the Metrics app compute page in [Understand the metrics app compute page](../enterprise/metrics-app-compute-page.md). This example shows information specific to monitoring **Eventhouse UpTime**.

> [!NOTE]
> You must be a capacity administrator to monitor capacity usage. For more information, see [Understand Microsoft Fabric admin roles](../admin/roles.md).

The following image shows a sample compute page from monitoring capacity in the Fabric Capacity Metric app:

:::image type="content" source="media/real-time-intelligence-consumption/kusto-up-time.png" alt-text="Screenshot of uptime in Microsoft Fabric Capacity Metric app." lightbox="media/real-time-intelligence-consumption/kusto-up-time.png":::

Here are some insights you can take from the example:

* The capacity being examined is called *rtafielddemo*.
* The capacity units for the selected day were used by a single workspace called *RTA Field Demo*.
* The *Items* view is filtered to show both *Eventhouse* and *KQL Database*.
* Select a single item, such as an *Eventhouse item*, breaks down the CU usage by operations.
* The utilization graph, on the right side of the app, shows nearly 100% CU usage over time. This high utilization can explain query throttling experienced by users and indicates a need to increase the capacity units.

> [!NOTE]
> To better understand your Eventhouse compute size, see [Understand Eventhouse compute usage](eventhouse-compute-observability.md).

When Capacity Scheduler is configured, the Fabric Capacity Metrics app may show a higher baseline CU usage during scheduled windows. Correlate the scheduled windows with the utilization graph to accurately interpret capacity consumption.

## Storage billing

Storage is billed separately from your Fabric or Power BI Premium Capacity units. Data ingested into a KQL database is stored in two tiers of storage: OneLake Cache Storage, and OneLake Standard Storage.

* **OneLake Cache Storage** is premium storage that is utilized to provide the fastest query response times. When you set the [cache policy](/azure/data-explorer/kusto/management/cachepolicy?context=/fabric/context/context-rti&pivots=fabric), you affect this storage tier. For instance, if you typically query back seven days then you can set the cache retention to seven days for best performance. This storage tier is comparable to the Azure ADLS (Azure Data Lake Storage) premium tier.

    > [!NOTE]
    > Enabling the [Capacity Scheduler](eventhouse-smart-capacity-control.md) means that you aren't charged for *OneLake Cache Storage*. When a scheduled minimum is configured, the eventhouse maintains a guaranteed baseline during those windows, while remaining elastic with autoscale outside of them. Cache storage costs are included in the capacity charges. For more information, see [Configure Capacity Scheduler](eventhouse-smart-capacity-control.md).

* **OneLake Standard Storage** is standard storage that is used to persist and store all queryable data. When you set the [retention policy](data-policies.md#data-retention-policy), you affect this storage tier. For instance, if you need to maintain 365 days of queryable data you can set the retention to 365 days. This storage tier is comparable to the Azure ADLS (Azure Data Lake Storage) hot tier.

### Monitor OneLake Storage

The [Microsoft Fabric Capacity Metric app](../enterprise/metrics-app.md) allows any capacity administrator to monitor OneLake Storage. Learn how to understand the Metrics app storage page in [Understand the metrics app storage page](../enterprise/metrics-app-storage-page.md).

The following image shows a sample storage page from monitoring a KQL database in the Fabric Capacity Metric app:

:::image type="content" source="media/real-time-intelligence-consumption/fabric-capacity-metrics.png" alt-text="Screenshot of Fabric capacity metrics app with data from Real-Time Intelligence.":::

## Related content

* [Microsoft Fabric concepts and licenses](../enterprise/licenses.md)
* [What is the Microsoft Fabric Capacity Metrics app?](../enterprise/metrics-app.md)
* [Eventhouse compute usage](eventhouse-compute-observability.md)
* [Surge protection](../enterprise/surge-protection.md)
