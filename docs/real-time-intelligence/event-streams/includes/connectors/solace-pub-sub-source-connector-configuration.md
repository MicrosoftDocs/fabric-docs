---
title: Solace PubSub+ connector for Fabric event streams
description: The include file has the common content for configuring a Solace PubSub+ connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---


1. On **Configure connection settings**, select **New connection**. If you already have a connection to your Solace PubSub+ broker, select it from the **Connection** dropdown list, and then go to step 3.

    :::image type="content" source="./media/solace-pub-sub-source-connector/new-connection-button.png" alt-text="Screenshot that shows the Connect page the New connection link highlighted." lightbox="./media/solace-pub-sub-source-connector/new-connection-button.png":::

1. In the **Connection settings** section, follow these steps:
    1. For **Solace PubSub+ Broker URL**, enter the Solace Message Format (SMF) URI, starting with `tcps://`.

        > [!NOTE]
        > The Solace PubSub+ source supports TLS/SSL-secured SMF connections between your Solace broker and Eventstream.
        > TLS/SSL connections are only supported if the server certificate is signed by a Certificate Authority (CA) included in the [trusted CA list](https://github.com/microsoft/fabric-event-streams/blob/main/References/certificate-authority-list/trusted-ca-list.txt).
    1. For **Connection name**, enter a name for the connection to the Solace PubSub+ broker.
    1. For **Data gateway**, select the appropriate option based on your network configuration:
        - If you connect to your Solace PubSub+ broker over the public internet, select **(none)**.
        - If you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

        > [!NOTE]
        > If you select a data gateway, skip the test connection step in this connection creation wizard.
    1. Confirm that **Username & Password** is selected for **Authentication kind**, and then enter the **Username** and **Password** of your Solace PubSub+ client.

        :::image type="content" source="./media/solace-pub-sub-source-connector/connection-settings.png" alt-text="Screenshot that shows the Connection settings section.":::
    1. Select **Connect**.
1. Under **Configure Solace PubSub+ source**, for **Type**, select **Topics** or **Queue**.
    - If you selected **Queue**, make sure the queue exists, and then enter the queue name in **Enter topic(s) or queue name**.

        > [!NOTE]
        > If you aren't the owner of the queue, ensure you have **Consume**, **Modify Topic**, or **Delete** permission. **No Access** and **Read Only** permissions don't work.
    - If you selected **Topics**, enter one or more topic names in **Enter topic(s) or queue name**. Separate multiple topic names with commas.
1. Enter the **Message vpn name**. Ensure you have appropriate permissions on the Message VPN.
1. Optionally, expand **Advanced settings** and configure the following settings:
    - **Map user properties**: Select `TRUE` to forward the Solace user properties of each message as event headers.
    - **Map solace standard properties**: Select `TRUE` to forward the Solace standard message properties of each message as event headers.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).



