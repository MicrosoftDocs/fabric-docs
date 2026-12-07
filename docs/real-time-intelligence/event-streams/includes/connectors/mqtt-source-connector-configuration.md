---
title: MQTT connector for Fabric event streams
description: The include files has the common content for configuring a Message Queuing Telemetry Transport (MQTT) connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/07/2026
author: xujxu
ms.author: xujiang2
---


1. On the **Connect** page, select **New connection**.

    :::image type="content" source="./media/mqtt-source-connector/new-connection-button.png" alt-text="Screenshot that shows the Connect page the New connection link highlighted." lightbox="./media/mqtt-source-connector/new-connection-button.png":::

    If there's an existing connection to your MQTT source, select that existing connection.
1. To create a new cloud connection, enter the following information:

    :::image type="content" source="./media/mqtt-source-connector/connection-settings.png" alt-text="Screenshot that shows the Connection settings section.":::  

    1. **MQTT Broker URL**: enter the URL of your MQTT broker. The supported protocols are `ssl://`, `wss://`, and `tcp://`.

        > [!NOTE]
        > The MQTT source supports Transport Layer Security (TLS) or Secure Sockets Layer (SSL) secured MQTT connections between your MQTT broker and Eventstream.
        > If the server certificate isn't signed by a Certificate Authority (CA) included in the [trusted CA list](https://github.com/microsoft/fabric-event-streams/blob/main/References/certificate-authority-list/trusted-ca-list.txt), you can provide a custom certificate under **TLS/mTLS settings**.

    1. **Connection name**: enter a name for the connection to the MQTT.
    1. Enter the **Username** and **Password** of your MQTT broker.
    1. Select **Connect**.

1. For **Topic name**, enter the MQTT topic to subscribe to. The connector supports only a single topic.
1. For **Version**, select either **V5** or **V3** based on your MQTT broker's protocol version.
1. If your MQTT broker requires mTLS, expand **TLS/mTLS settings** and configure the following options as needed.

    [!INCLUDE [secure-connection-settings-common](./secure-connection-settings-common.md)]

    :::image type="content" source="./media/mqtt-source-connector/next.png" alt-text="Screenshot that shows the Configure connection settings page." lightbox="./media/mqtt-source-connector/next.png"::: 

[!INCLUDE [secure-certificate-requirements](./secure-certificate-requirements.md)]

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).

