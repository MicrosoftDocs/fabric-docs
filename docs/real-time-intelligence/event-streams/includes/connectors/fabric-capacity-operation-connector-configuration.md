---
title: Fabric capacity operation events connector for Fabric event streams
description: The include file has the common content for configuring Fabric capacity operation events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/07/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** screen, select the **Event types** that you want to capture in the event stream. By default, the connector captures all supported events.

    :::image type="content" source="./media/fabric-capacity-operation-source-connector/select-event-types.png" alt-text="Screenshot that shows the Connect page for Fabric capacity operation events.":::
1. For **Event scope**, select the Fabric capacity for which you want to stream capacity operation events. You need to be a capacity admin on the selected capacity to stream its capacity operation events.

   :::image type="content" border="true" source="media/fabric-capacity-operation-source-connector/connect.png" alt-text="A screenshot of the Connect screen.":::

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).
