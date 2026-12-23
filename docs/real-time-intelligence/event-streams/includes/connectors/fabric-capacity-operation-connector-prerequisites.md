---
title: Fabric capacity operation events connector - prerequisites
description: The include file has the prerequisites for Fabric capacity operation events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ai-usage: ai-assisted
ms.date: 12/22/2026
author: xujxu
ms.author: xujiang2
---

[!INCLUDE [consume-fabric-events-regions](consume-fabric-events-regions.md)]

Fabric capacity operation events provide granular, per-operation information about workload activity that consumes capacity units (CUs) on your Fabric capacity. Use these events to create alerts related to your capacity operations in Activator, or store them in an eventhouse for granular or historical analysis.

By using Fabric eventstreams, you can capture these Fabric capacity operation events, transform them, and route them to various destinations in Fabric for further analysis. This seamless integration of Fabric capacity operation events within Fabric eventstreams gives you detailed visibility into which workspaces, items, workloads, and identities are consuming CUs on your capacity.

Fabric eventstreams support the following Fabric capacity operation events:

| Event type name | Description |
| --------------- | ----------- |
| Microsoft.Fabric.CapacityOperationEvents.Operation | Emitted for every operation that consumes provisioned capacity or uses on-demand billing. |

> [!NOTE]
> Operation events that use data schema version 1.1 don't distinguish between operations that use provisioned capacity and operations that use on-demand billing. Version 1.2 adds the `billingMode` and `billingCategory` properties for billing attribution. For more information, see [Explore Fabric capacity operation events](../../../../real-time-hub/explore-fabric-capacity-operation-events.md).


## Prerequisites

[!INCLUDE [event-consumer-region-note](../../../../real-time-hub/includes/event-consumer-region-note.md)]

- Access to a workspace in the Fabric capacity license mode or the Trial license mode with Contributor or higher permissions.  
- A Fabric capacity where you have capacity admin role.
