---
title: Fabric capacity overview events connector - prerequisites
description: The include file has the prerequisites for Fabric capacity overview events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/22/2026
author: xujxu
ms.author: xujiang2
---

[!INCLUDE [consume-fabric-events-regions](consume-fabric-events-regions.md)]

Fabric capacity overview events provide summary-level information about your capacity. Use these events to create alerts about your capacity health in Activator, or store them in an eventhouse for granular or historical analysis.

By using Fabric eventstreams, you can capture these Fabric capacity overview events, transform them, and route them to various destinations in Fabric for further analysis. This seamless integration of Fabric capacity overview events within Fabric eventstreams gives you greater flexibility for monitoring and analyzing activities in your Fabric capacity.

Fabric eventstreams support the following Fabric capacity overview events:

| Event type name | Description |
| --------------- | ----------- |
| Microsoft.Fabric.Capacity.Summary | Emitted every 30 seconds to summarize provisioned-capacity usage during that interval. On-demand billing consumption isn't included. |
| Microsoft.Fabric.Capacity.State | Emitted when a capacity’s state changes. For example, when a capacity is paused or resumed. |
| Microsoft.Fabric.Capacity.OnDemandSummary | Emitted to report a rolling 24-hour usage snapshot for each on-demand billing category on a capacity. |

> [!NOTE]
> Fabric emits `Microsoft.Fabric.Capacity.OnDemandSummary` events only for an F0 capacity, or for a paid F capacity with at least one on-demand billing category enabled. For more information, see [Explore Fabric capacity on-demand overview events](../../../../real-time-hub/explore-fabric-capacity-on-demand-overview-events.md).


## Prerequisites

- Access to a workspace in the Fabric capacity license mode or the Trial license mode with Contributor or higher permissions.
- A Fabric capacity where you have capacity admin role.
