---
title: MongoDB CDC connector for Fabric event streams
description: This file has the common content for configuring a Mongo Change Data Capture (CDC) connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/10/2026
author: xujxu
ms.author: xujiang2
---

1. Select **MongoDB instance type**: either **MongoDB Atlas** or **MongoDB (Self-managed)**.

1. **Connection**:
    1. If you choose **MongoDB Atlas**:

        1. On the **Connect** screen, under **Connection**, select **New connection**.

            :::image type="content" source="media/mongodb-change-data-capture-connector/new-connection-link.png" alt-text="Screenshot that shows the Connect page." lightbox="media/mongodb-change-data-capture-connector/new-connection-link.png":::

        1. Enter the following **Connection settings** and **Connection credentials**:

        - **Server**: The connection string for your Atlas cluster, for example `cluster0.example.mongodb.net`.
        - **Cluster**: This field is optional. The cluster name is already part of the Server, so you can leave this blank.
        - **Connection name**: Automatically generated, or you can enter a new name for this connection.
        - **Username** and **Password**: Credentials for a user with at least the `read` role. Make sure the user has access to the target database and collections.

            :::image type="content" source="media/mongodb-change-data-capture-connector/connect-atlas.png" alt-text="A screenshot of the connection settings for MongoDB Atlas." lightbox="media/mongodb-change-data-capture-connector/connect-atlas.png":::

    1. If you choose **MongoDB (Self-managed)**:

        1. On the **Connect** screen, under **Connection**, select **New connection** to create a cloud connection.

            :::image type="content" source="media/mongodb-change-data-capture-connector/new-connection-link.png" alt-text="Screenshot that shows the Connect page." lightbox="media/mongodb-change-data-capture-connector/new-connection-link.png":::

        1. Enter the following **Connection settings** and **Connection credentials**:

        - **Server**: The connection string for your self-managed MongoDB server, for example `mongodb0.example.com:27017`.
        - **Connection name**: Automatically generated, or you can enter a new name for this connection.
        - **Username** and **Password**: Specify a user with read or higher permissions to the target database and collections.

            :::image type="content" source="media/mongodb-change-data-capture-connector/connect.png" alt-text="A screenshot of the connection settings for MongoDB (Self-managed)." lightbox="media/mongodb-change-data-capture-connector/connect.png":::

1. Enter the following information to configure the MongoDB CDC data source, and then select **Next**.

    - **Databases**: Select **All (Default)** or **Enter database names**. If you choose **Enter database names**, provide a comma-separated list of regular expressions that match the database names to monitor.
    - **Collections**: Select **All (Default)** or **Enter collection names**. If you choose **Enter collection names**, provide a comma-separated list of regular expressions that match fully qualified namespaces (for example `dbName.collectionName`) of the MongoDB collections to monitor.

1. You can expand **Advanced settings** to access more configuration options for the MongoDB CDC source:
   - **Snapshot mode**: Options are:
     - `Initial` (default): Specifies that the connector reads a snapshot when either no offset is found or if the oplog/change stream no longer contains the previous offset.
     - `InitialOnly`: The connector performs a database snapshot. After the snapshot completes, the connector stops, and doesn't stream event records for subsequent database changes.
     - `NoData`: The connector captures the structure of all relevant collections, but it doesn't create READ events to represent the data set at the point of the connector’s start-up.
   - **Connection options**: Select **Add** to specify more key-value options for the MongoDB connection string, such as `authSource` = `admin`. Each key must be unique.

   :::image type="content" source="media/mongodb-change-data-capture-connector/table.png" alt-text="Screenshot that shows the Databases, Collections, and Advanced settings for the MongoDB (CDC) source." lightbox="media/mongodb-change-data-capture-connector/table.png":::

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


