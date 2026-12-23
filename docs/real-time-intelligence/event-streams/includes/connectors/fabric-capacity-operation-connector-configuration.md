---
title: Fabric capacity operation events connector for Fabric event streams
description: The include file has the common content for configuring Fabric capacity operation events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/22/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** screen, in the **Select event type(s)** section, select the **Event type(s)** that you want to capture in the eventstream. By default, the connector captures all supported events.

    :::image type="content" source="./media/fabric-capacity-operation-source-connector/select-event-types.png" alt-text="Screenshot that shows the Connect page for Fabric capacity operation events.":::
1. Optionally, to see the schema of each selected event type, select **View selected event type schemas**.
1. Confirm that **Event scope** is set to **By capacity**.
1. For **Capacity**, select the Fabric capacity whose operation events you want to stream. The list shows only the capacities where you have the capacity admin role.

   :::image type="content" border="true" source="media/fabric-capacity-operation-source-connector/connect.png" alt-text="A screenshot of the Connect screen.":::
1. Optionally, in the **Set filters** section, add filters to set the filter conditions by selecting fields to watch and the alert value. Only fields that are common across the selected event types are available. To add a filter:
    1. Select **+ Filter**.
    1. Select a field.
    1. Select an operator.
    1. Select one or more values to match.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).
