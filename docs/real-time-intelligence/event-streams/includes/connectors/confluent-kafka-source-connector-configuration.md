---
title: Confluent Cloud for Apache Kafka connector for Fabric event streams
description: This file has the common content for configuring Confluent Cloud for Apache Kafka connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---

1. On **Choose data source**, select **Confluent Cloud for Apache Kafka**. 

    :::image type="content" source="./media/confluent-kafka-source-connector/select-confluent.png" alt-text="Screenshot that shows the selection of Confluent as the source type in the Get events wizard.":::
1. On **Configure connection settings**, select **New connection**. If you already have a connection to your Confluent cluster, select it from the **Connection** dropdown list, and then go to step 6.

    :::image type="content" source="./media/confluent-kafka-source-connector/new-connection-link.png" alt-text="Screenshot that shows the selection of the New connection link on the Connect page of the Get events wizard.":::    
1. In the **Connection settings** section, for **Bootstrap server**, enter one or more bootstrap server addresses from **Cluster Settings** on your Confluent Cloud cluster home page. Separate multiple addresses with commas (,).  
1. In the **Connection credentials** section, follow these steps:
    1. For **Connection name**, enter a name for the connection. 
    1. For **Data gateway**, select the appropriate option based on your Confluent cluster's network configuration:
        - If your Confluent cluster is publicly accessible, select **(none)**.
        - If your Confluent cluster is in a private network and you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

        > [!NOTE]
        > If you select a data gateway, skip the test connection step in this connection creation wizard.
    1. For **Authentication kind**, confirm that **API Key** is selected. 
    1. For **Key** and **Secret**:
        1. Navigate to your Confluent Cloud.
        1. Select **API Keys** on the side menu. 
        1. Select the **Add key** button to create a new API key. 
        1. Copy the **API Key** and **Secret**. 
        1. Paste those values into the **Key** and **Secret** fields. 
            > [!NOTE]
            > If you only use mTLS to do the authentication, you can add any string in the **Key** field during connection creation. 

            :::image type="content" source="./media/confluent-kafka-source-connector/confluent-connection-settings-page-1.png" alt-text="Screenshot that shows the first page of the Confluent connection settings.":::        
1. Select **Connect**.
1. On **Configure connection settings**, scroll to the **Configure Confluent Cloud for Apache Kafka data source** section. Enter the information to complete the configuration of the Confluent data source. 
    1. For **Topic name**, enter a topic name from your Confluent Cloud. You can create or manage your topic in the Confluent Cloud Console. 
    1. For **Consumer group**, enter a consumer group of your Confluent Cloud. It provides you with the dedicated consumer group for getting the events from Confluent Cloud cluster. 
    1. For **Reset auto offset**, select where the connector starts reading when the consumer group has no committed offset, or when the committed offset no longer exists:
        - `EARLIEST`: Start reading from the earliest available offset.
        - `LATEST`: Start reading from the latest offset.
    1. If your Kafka cluster requires mTLS, expand **TLS/mTLS settings** and configure the following options as needed.  
        When both **Trust CA Certificate** and **Client certificate and key** are enabled and configured, the system automatically uses **mTLS** to establish the connection. No separate security protocol selection is required.

        [!INCLUDE [secure-connection-settings-common](./secure-connection-settings-common.md)]

         :::image type="content" source="./media/confluent-kafka-source-connector/configure-data-source.png" alt-text="Screenshot that shows the second page - Configure Confluent data source page - of the Confluent connection settings."::: 
    
    1. You may expand **Additional settings** to configure **TLS verify hostname**, **TLS cipher suites**, and **TLS revocation mode**:
        - **TLS verify hostname**: Controls whether hostname verification is enabled for the TLS connection. The default value is **True**.
        - **TLS cipher suites**: Specifies which TLS cipher suites the client can use. The default value is **Use system defaults**.
        - **TLS revocation mode**: Controls whether client certificate revocation checking is enabled for the TLS connection. The default value is **Off**.

        :::image type="content" source="./media/confluent-kafka-source-connector/configure-additional-settings.png" alt-text="Screenshot that shows the additional settings of Confluent TLS/mTLS settings."::: 

    1. If your data is encoded with Confluent Schema Registry, configure the schema registry settings as described in [Connect to Confluent schema registry to decode data](#connect-to-confluent-schema-registry-to-decode-data).

[!INCLUDE [secure-certificate-requirements](./secure-certificate-requirements.md)]

### Connect to Confluent schema registry to decode data

Eventstream's Confluent Cloud for Apache Kafka streaming connector can decode data that's produced with the Confluent serializer and its Schema Registry from Confluent Cloud. To decode data that's encoded with the Confluent Schema Registry serializer, Eventstream needs to retrieve the schema from the Confluent Schema Registry. Without access to the schema, Eventstream can't preview, process, or route the incoming data.

On **Configure connection settings**, expand **Advanced settings** to configure the Confluent Schema Registry connection:

1. For **Define and serialize data**, select `Yes, I want to define and serialize source data` to serialize the data into a standardized format. If you select `No, keep data unchanged (pass-through)`, the data stays in its original format and passes through without modification.
1. For **Is data encoded with schema registry?**, select **Yes**. The events are decoded and converted from Avro to JSON.
1. If you configured **TLS/mTLS settings**, for **Use broker TLS certificates (preview)**, select **True** to use the Kafka broker's TLS/mTLS certificates to secure the connection to the Confluent Schema Registry. Select this option when the broker and the schema registry use the same certificate configuration.
1. For **Connection for schema registry**, select an existing connection, or select **New connection** to configure access to your Confluent Schema Registry:
    - **Schema Registry URL**: Enter the public endpoint of your schema registry.
    - **Connection name**: Enter a name for the connection.
    - **Data gateway**: Select **(none)** if your schema registry is publicly accessible, or select a streaming virtual network data gateway.
    - **Authentication kind**: Confirm that **API Key** is selected.
    - **Key** and **Secret**: In your Confluent Cloud environment, go to **Schema Registry**, and copy the API key and secret. Ensure the account that created this API key has **DeveloperRead** or higher permission on the schema.
    - **Privacy Level**: Select **None**, **Private**, **Organizational**, or **Public**.
1. For **JSON output decimal format**, select how decimal values from the source are serialized in the JSON output:
    - `Base64`: Serialize as Base64-encoded data.
    - `Numeric`: Serialize as numbers.

    :::image type="content" source="./media/confluent-kafka-source-connector/confluent-schema-registry.png" alt-text="Screenshot that shows advanced settings of the Confluent schema registry settings.":::
