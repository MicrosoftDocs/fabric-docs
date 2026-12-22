---
title: Fabric Job Events Source in Eventstream
description: Fabric job events let you capture and route job activity in real time. Learn how to add a Fabric job event source to an eventstream and start streaming.
ms.reviewer: xujiang2
ms.topic: how-to
ms.date: 12/20/2026
author: xujxu
ms.author: xujiang2
ms.search.form: Source and Destination
---

# Add Fabric job events to an eventstream

This article shows you how to add Fabric job event source to an eventstream.

[!INCLUDE [fabric-job-source-connector-prerequisites](includes/connectors/fabric-job-source-connector-prerequisites.md)]


## Add Fabric job events as a source

[!INCLUDE [launch-connect-external-source](./includes/launch-connect-external-source.md)]

On the **Select a data source** page, search for and select **Connect** on the **Job events** tile.

:::image type="content" source="./media/add-source-fabric-job/select-fabric-job-events.png" alt-text="Screenshot that shows the selection of Fabric Job events as the source type in the Select a data source window.":::



## Configure and connect to Fabric job events

[!INCLUDE [fabric-job-source-connector-configuration](includes/connectors/fabric-job-source-connector-configuration.md)]

## View updated eventstream

1. Once the connection is created, you can see the Fabric job events source added to your eventstream in **Edit mode**. Select **Publish** to publish the eventstream and capture the job events.

    :::image type="content" source="media/add-source-fabric-job/fabric-job-events-edit.png" alt-text="Screenshot of the Fabric job events source added to the eventstream." lightbox="media/add-source-fabric-job/fabric-job-events-edit.png":::

    > [!NOTE]
    > Before proceeding with event transformation or routing, ensure that job events are triggered and successfully sent to the eventstream.

1. If you want to transform the Fabric job events, open your eventstream and select **Edit** to enter **Edit mode**. Then you can add operations to transform the Fabric job events or route them to a destination such as a lakehouse.

    :::image type="content" source="media/add-source-fabric-job/fabric-job-events-live.png" alt-text="Screenshot of the Fabric job events in Live view, where you can select Edit." lightbox="media/add-source-fabric-job/fabric-job-events-live.png":::

[!INCLUDE [known-issues-discrete-events](./includes/known-issues-discrete-events.md)]



## Related content

- [Azure Blob Storage events](add-source-azure-blob-storage.md)
- [Create eventstreams for discrete events](create-eventstreams-discrete-events.md)


