---
title: Fabric Job events connector - prerequisites
description: The include file has the prerequisites for using Fabric Job events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ai-usage: ai-assisted
ms.date: 12/20/2026
author: xujxu
ms.author: xujiang2
---

[!INCLUDE [consume-fabric-events-regions](consume-fabric-events-regions.md)]

Job events allow you to subscribe to changes produced when Fabric runs a job. For example, you can react to changes when refreshing a semantic model, running a scheduled pipeline, or running a notebook. Each of these activities can generate a corresponding job, which in turn generates a set of corresponding job events. 

By using Fabric event streams, you can capture these job events, transform them, and route them to various destinations in Fabric for further analysis. This seamless integration of job events within Fabric event streams gives you greater flexibility for monitoring and analyzing your jobs.

## Event types

| Event type name | Description |
| --------------- | ----------- |
| Microsoft.Fabric.ItemJobCreated | Raised when the Fabric platform creates or triggers a job, manually or scheduled. |
| Microsoft.Fabric.ItemJobStatusChanged | Raised when the job status changes to another nonterminal state. <p>This event isn't raised if the workload doesn't push when the status changes. The job status might change from created to completed soon. |
| Microsoft.Fabric.ItemJobSucceeded | Raised when the job completes. |     
| Microsoft.Fabric.ItemJobFailed | Raised when the job fails, including job getting stuck or canceled. |

## Prerequisites

[!INCLUDE [event-consumer-region-note](../../../../real-time-hub/includes/event-consumer-region-note.md)]

- Get access to a workspace in the Fabric capacity license mode (or) the Trial license mode with Contributor or higher permissions.
- **Read** permission on the Fabric item whose job events you want to capture.
