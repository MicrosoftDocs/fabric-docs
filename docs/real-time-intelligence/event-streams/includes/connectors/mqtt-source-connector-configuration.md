---
title: MQTT connector for Fabric event streams
description: The include files has the common content for configuring a Message Queuing Telemetry Transport (MQTT) connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---


1. On **Configure connection settings**, select **New connection**. If you already have a connection to your MQTT broker, select it from the **Connection** dropdown list, and then go to step 3.

    :::image type="content" source="./media/mqtt-source-connector/new-connection-button.png" alt-text="Screenshot that shows the Connect page the New connection link highlighted." lightbox="./media/mqtt-source-connector/new-connection-button.png":::
1. To create a new cloud connection, enter the following information:

    :::image type="content" source="./media/mqtt-source-connector/connection-settings.png" alt-text="Screenshot that shows the Connection settings section.":::  

    1. **MQTT Broker URL**: enter the URL of your MQTT broker. The supported protocols are `ssl://`, `wss://`, and `tcp://`.

        > [!NOTE]
        > The MQTT source supports Transport Layer Security (TLS) or Secure Sockets Layer (SSL) secured MQTT connections between your MQTT broker and Eventstream.
        > If the server certificate isn't signed by a Certificate Authority (CA) included in the [trusted CA list](https://github.com/microsoft/fabric-event-streams/blob/main/References/certificate-authority-list/trusted-ca-list.txt), you can provide a custom certificate under **TLS/mTLS settings**.

    1. **Connection name**: enter a name for the connection to the MQTT broker.
    1. **Data gateway**: select the appropriate option based on your network configuration:
        - If you connect to your MQTT broker over the public internet, select **(none)**.
        - If you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

        > [!NOTE]
        > If you select a data gateway, skip the test connection step in this connection creation wizard.
    1. **Authentication kind**: select how the connector authenticates to your MQTT broker:
        - If your broker uses user name and password authentication, select **Username & Password**, and then enter the **Username** and **Password** of your MQTT broker.
        - If your broker authenticates clients with mTLS, select **Anonymous**. You don't need a user name or password. Instead, provide the client certificate under **TLS/mTLS settings** in a later step.
    1. Select **Connect**.

1. Under **Configure MQTT data source**, for **Topic name**, enter the MQTT topic to subscribe to. The connector supports only a single topic.
1. For **Version**, select either **V5** or **V3** based on your MQTT broker's protocol version.
1. Under **TLS/mTLS settings**, configure the following options as needed. For example, trust a custom CA certificate for your broker, or provide a client certificate if your broker requires mTLS.

    [!INCLUDE [secure-connection-settings-common](./secure-connection-settings-common.md)]

    :::image type="content" source="./media/mqtt-source-connector/next.png" alt-text="Screenshot that shows the Configure connection settings page." lightbox="./media/mqtt-source-connector/next.png"::: 

[!INCLUDE [secure-certificate-requirements](./secure-certificate-requirements.md)]

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).

