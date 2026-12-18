---
title: Apache Kafka connector for Fabric event streams
description: This file has the common content for configuring Apache Kafka connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---

1. On **Configure connection settings**, select **New connection**. If you already have a connection to your Apache Kafka cluster, select it from the **Connection** dropdown list, and then go to step 5.

    :::image type="content" source="./media/apache-kafka-source-connector/new-connection-link.png" alt-text="Screenshot that shows the selection of the New connection link on the Connect page of the Get events wizard.":::    
1. In the **Connection settings** section, for **Bootstrap server**, enter one or more Kafka bootstrap server addresses. Separate multiple addresses with commas (,).

    :::image type="content" source="./media/apache-kafka-source-connector/bootstrap-server.png" alt-text="Screenshot that shows the selection of the Apache Kafka Bootstrap server field on the Connect page of the Get events wizard.":::   
1. In the **Connection credentials** section, follow these steps:
    1. For **Connection name**, enter a name for the connection. 
    1. For **Data gateway**, select the appropriate option based on your Apache Kafka cluster's network configuration:
        - If your Apache Kafka cluster is publicly accessible, select **(none)**.
        - If your Apache Kafka cluster is in a private network and you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

        > [!NOTE]
        > If you select a data gateway, skip the test connection step in this connection creation wizard.
    1. For **Authentication kind**, confirm that **API Key** is selected. 
    1. For **Key** and **Secret**, enter API key and key Secret.  
        > [!NOTE]
        > If you only use mTLS to do the authentication, you can add any string in the Key section during connection creation.     
1. Select **Connect**.
1. Now, on **Configure connection settings**, follow these steps.
    1. For **Topic name**, enter the Kafka topic name.
    1. For **Consumer group**, enter the consumer group of your Apache Kafka cluster. This field provides you with a dedicated consumer group for getting events.  
    1. For **Reset auto offset**, select where the connector starts reading when the consumer group has no committed offset, or when the committed offset no longer exists:
        - `EARLIEST`: Start reading from the earliest available offset.
        - `LATEST`: Start reading from the latest offset.
    1. For **Security protocol**, select one of the following options: 
        - **SASL_SSL**: Use this option when your Kafka cluster uses SASL-based authentication. By default, the Kafka broker’s server certificate must be signed by a Certificate Authority (CA) included in the [trusted CA list](https://github.com/microsoft/fabric-event-streams/blob/main/References/certificate-authority-list/trusted-ca-list.txt). If your Kafka cluster uses a custom CA, you can configure it by using **TLS/mTLS settings**.
        - **SSL (mTLS)**: Use this option when your Kafka cluster requires mTLS authentication, and you must configure both a custom server CA certificate and a client certificate in **TLS/mTLS settings**.
    1. If you select **SASL_SSL**, for **SASL mechanism**, select `PLAIN`, `SCRAM-SHA-256`, or `SCRAM-SHA-512` to match your Kafka cluster's configuration.
    1.  If your Kafka cluster uses a custom CA or requires mTLS, expand **TLS/mTLS settings** and configure the following options as needed:

        [!INCLUDE [secure-connection-settings-common](./secure-connection-settings-common.md)]

    :::image type="content" source="./media/apache-kafka-source-connector/configure-source-section.png" alt-text="Screenshot that shows the first page of the Apache Kafka connection settings." lightbox="./media/apache-kafka-source-connector/configure-source-section.png":::   

[!INCLUDE [secure-certificate-requirements](./secure-certificate-requirements.md)]
