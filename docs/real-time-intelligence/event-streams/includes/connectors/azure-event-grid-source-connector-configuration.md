---
title: Azure Event Grid connector for Fabric eventstreams
description: The include file has common content for configuring an Azure Event Grid connector for Fabric eventstreams and real-time hub.
ms.topic: include
ms.date: 12/17/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

On the **Connection settings** page, follow these steps:

1. For **Subscription**, select the Azure subscription that has the Event Grid namespace.

1. For **Namespace name**, select your Event Grid namespace from the dropdown list.

    After you select the namespace, Fabric checks the managed identity permissions, whether Message Queuing Telemetry Transport (MQTT) is enabled for the namespace, and whether routing is set up. The options in the next step depend on the results.

1. The contents of the **Namespace topic** section vary depending on whether MQTT is enabled:

    - If MQTT isn't enabled for the namespace, for **Namespace topic**, select **Create a new topic** or **Select an existing topic**. If you choose **Select an existing topic**, select the topic from the dropdown list.

      :::image type="content" source="./media/azure-event-grid-source-connector/configuration-settings.png" alt-text="Screenshot that shows configuration settings for an Azure Event Grid namespace when MQTT isn't enabled." :::

    - If the namespace has MQTT enabled and routing is already set up, you don't need to select a topic. Fabric uses the existing routing topic. Routing to a topic outside the namespace isn't supported.

      :::image type="content" source="./media/azure-event-grid-source-connector/configuration-settings-mqtt-routing.png" alt-text="Screenshot that shows configuration settings for an Event Grid namespace when MQTT and routing are enabled." :::

    - If the namespace has MQTT enabled but routing isn't enabled, for **Namespace topic**, select one of the following options:

      - **Enable routing and create a new topic**: Enables routing on the namespace to a new namespace topic. Optionally, select **Add enrichment** to add enrichments to the routed messages. For each enrichment, enter a **Key**, select a **Type** (`Static` or `Dynamic`), and enter a **Value**. For more information, see [Enrichments for MQTT routed messages](/azure/event-grid/mqtt-routing-enrichment).
      - **Do not enable routing, create a new topic only**: Creates a new namespace topic without enabling routing.

      :::image type="content" source="./media/azure-event-grid-source-connector/configuration-settings-mqtt-no-routing.png" alt-text="Screenshot that shows configuration settings for an Azure Event Grid namespace when MQTT is enabled but routing isn't enabled." :::


### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).

