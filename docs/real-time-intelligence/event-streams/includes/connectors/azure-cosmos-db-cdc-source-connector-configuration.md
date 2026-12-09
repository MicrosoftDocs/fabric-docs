---
title: Azure Cosmos DB CDC connector for Fabric event streams
description: Include file that provides the common content for configuring an Azure Cosmos DB Change Data Capture (CDC) connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/08/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** screen, under **Connection**, select **New connection** to create a cloud connection linking to your Azure Cosmos DB database.

    :::image type="content" source="media/azure-cosmos-db-cdc-source-connector/new-connection-link.png" alt-text="Screenshot that shows the Connect page with the New connection link selected." lightbox="media/azure-cosmos-db-cdc-source-connector/new-connection-link.png":::   
1. On the **Connection settings** screen, enter the following information:

   - **Cosmos DB Endpoint:** Enter the URI or Endpoint for your Cosmos DB account that you copied from the Azure portal.
   - **Connection name**: Automatically generated, or you can enter a new name for this connection.
   - **Account key:** Enter the Primary Key for your Azure Cosmos DB account that you copied from the Azure portal.

   :::image type="content" border="true" source="media/azure-cosmos-db-cdc-source-connector/connect.png" alt-text="A screenshot of the Connection settings for the Azure Cosmos DB CDC source.":::
1. Select **Connect**.

1. Provide the following information for your Azure Cosmos DB resources.

   - **Database:** Enter the name of your Azure Cosmos DB database.
   - **Container ID:** Enter the ID of the container you want to capture changes from.
   - **Offset policy:** Select where the connector starts reading the change feed when it has no saved progress, for example, the first time it runs.
     - `EARLIEST`: Reads from the beginning of the container. You get the current version of each existing item, followed by new changes.
     - `LATEST`: Reads only changes made after the connector starts.

   > [!NOTE]
   > The connector stores its progress in a container named `_cosmos.metadata.topic` in the same database. If this container doesn't exist, the connector creates it with [autoscale throughput](/azure/cosmos-db/provision-throughput-autoscale) of up to 4,000 RU/s, which adds cost to your Azure Cosmos DB account. On serverless accounts, the container is created without provisioned throughput. If you create the container yourself, use `/id` as the partition key. Because the connector writes to this container, use a read-write key, such as the primary key, not a read-only key.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


