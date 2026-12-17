---
title: Azure Service Bus connector for Fabric eventstreams
description: This file has the common content for configuring an Azure Service Bus connector for Fabric eventstreams and real-time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/17/2026
author: xujxu
ms.author: xujiang2
---


1. On **Configure connection settings**, select **New connection**.

    :::image type="content" source="./media/azure-service-bus-source-connector/new-connection-button.png" alt-text="Screenshot that shows the Connect page with the link for a new connection highlighted." lightbox="./media/azure-service-bus-source-connector/new-connection-button.png":::

    If there's an existing connection to your Azure Service Bus resource, select that existing connection, and then move on to configuring **Service Bus Type** in the following steps.

    :::image type="content" source="./media/azure-service-bus-source-connector/existing-connection.png" alt-text="Screenshot that shows the Connect page with an existing connection selected." lightbox="./media/azure-service-bus-source-connector/existing-connection.png":::

1. In the **Connection settings** section, for **Host Name**, enter the host name for your service bus. You can get the name from the **Overview** page of your Service Bus namespace. It's in the form of `NAMESPACENAME.servicebus.windows.net`.

    :::image type="content" source="./media/azure-service-bus-source-connector/host-name.png" alt-text="Screenshot that shows connection settings with a Service Bus namespace specified.":::

1. In the **Connection credentials** section, follow these steps:

    1. For **Connection name**, enter a name for the connection to the Service Bus queue or topic.

    1. For **Data gateway**, select the appropriate option based on your Service Bus namespace network configuration:
       - If your Service Bus namespace is public, select **(none)**.
       - If your Service Bus namespace is in a private network and you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

       > [!NOTE]
       > If you select a data gateway, skip the test connection step in this connection creation wizard.

    1. For **Authentication kind**, confirm that **Shared Access Key** is selected.

    1. For **Shared access key name**, enter the name of the shared access key.

    1. For **Shared Access Key**, enter the value of the shared access key.

        To get the access key's name and value, follow these steps:

        1. In the Azure portal, go to the page for your Service Bus namespace.
        1. On the left menu, select **Shared access policies**.
        1. Select the access key from the list. Note the name of the access key.
        1. Select the copy button next to the **Primary key** value.

    1. Select **Connect**.

    :::image type="content" source="./media/azure-service-bus-source-connector/connection-credentials.png" alt-text="Screenshot that shows connection credentials for an Azure Service Bus connector.":::

1. In the **Configure Azure Service Bus Source** section, follow these steps:

    1. For **Service Bus Type**, select **Topic** (default) or **Queue**.
    1. If you selected **Topic**:

       1. For **Topic name**, enter the name of the topic.
       1. For **Subscription**, enter the name of the subscription to that topic.

       :::image type="content" source="./media/azure-service-bus-source-connector/configure-service-bus-source.png" alt-text="Screenshot that shows topic information in the section for configuring an Azure Service Bus source." lightbox="./media/azure-service-bus-source-connector/configure-service-bus-source.png":::

       If you selected **Queue**, for **Queue name**, enter the name of the queue.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


