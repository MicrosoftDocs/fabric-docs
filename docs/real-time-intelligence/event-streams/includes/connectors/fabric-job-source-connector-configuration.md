---
title: Fabric Job events connector for Fabric event streams
description: The include files has the common content for configuring Fabric Job events connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/20/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** page, in the **Select event type(s)** section, select the **Event type(s)** that you want to capture in the eventstream.

    :::image type="content" source="./media/fabric-job-source-connector/select-event-types.png" alt-text="Screenshot that shows the selection of Job event types on the Connect page." lightbox="./media/fabric-job-source-connector/select-event-types.png":::
1. Optionally, to see the schema of each selected event type, select **View selected event type schemas**.
1. Confirm that **Event scope** is set to **By item**.
1. For **Item**, choose **Select an item**. In the **Select an item** dialog, browse the OneLake catalog by category (**All**, **Endorsed in your org**, **My data**, or **Favorites**), or filter by keyword or item type. Select the Fabric item whose job events you want to capture, and then choose **Select**.

    The item must be in a workspace on a Fabric capacity. Otherwise, the UI shows the error "This workspace does not support Fabric items".

    :::image type="content" source="./media/fabric-job-source-connector/source-workspace-item.png" alt-text="Screenshot that shows the configuration of source, workspace, and item." lightbox="./media/fabric-job-source-connector/source-workspace-item.png":::
1. Optionally, in the **Set filters** section, add filters to set the filter conditions by selecting fields to watch and the alert value. To add a filter:
    1. Select **+ Filter**. 
    1. Select a field.
    1. Select an operator.
    1. Select one or more values to match. 
 
        :::image type="content" source="./media/fabric-job-source-connector/set-filters.png" alt-text="Screenshot that shows the addition of a filter." lightbox="./media/fabric-job-source-connector/set-filters.png":::       

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).

