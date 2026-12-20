---
title: Fabric Workspace Item events connector for Fabric event streams
description: The include files has the common content for configuring Fabric Workspace Item events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/20/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** screen, first select  **Event type(s)** of interest that you want to capture in the eventstream. By default, all supported events are captured. To see the schema of each selected event type, select **View selected event type schemas**.

    :::image type="content" source="./media/fabric-workspace-source-connector/select-event-types.png" alt-text="Screenshot that shows the Connect page for Fabric Workspace item events.":::
1. For **Event scope**, select one of these options:
    - **By workspace**: Stream the item events of one workspace. For **Workspace**, select the workspace. You need at least the Viewer role on that workspace. The workspace must be on a Fabric capacity. Otherwise, the screen shows **This workspace does not support Fabric items**.
    - **Across this tenant**: Stream the item events of all workspaces in the tenant. This option appears only if you're a Fabric tenant admin.

   :::image type="content" border="true" source="media/fabric-workspace-source-connector/connect.png" alt-text="A screenshot of the Connect screen.":::
1. Optionally, in the **Set filters** section, select **+ Filter** to filter events based on a field value. Only fields that are common to all the selected event types are available.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


