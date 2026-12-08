---
title: Azure Cosmos DB CDC - prerequisites and connection details
description: This file has the prerequisites for adding an Azure Cosmos DB Change Data Capture (CDC) source and information on getting connection details.
ms.reviewer: xujiang2
ms.topic: include
ms.custom: sfi-image-nochange
ms.date: 12/08/2026
author: xujxu
ms.author: xujiang2
---

The Azure Cosmos DB Change Data Capture (CDC) source connector for Microsoft Fabric eventstreams lets you capture changes to items in an Azure Cosmos DB for NoSQL container. By using the `EARLIEST` offset policy, the connector first reads the current version of each existing item. The connector then monitors and records any future item-level changes. After the changes are captured in the eventstream, you can process this CDC data in real-time and send it to different destinations within Fabric for further processing or analysis.

## Prerequisites

- Access to a workspace with the **Fabric** capacity or **Fabric Trial** workspace type with Contributor or higher permissions.
- Access to an **Azure Cosmos DB for NoSQL** account and database.
- Your Azure Cosmos DB for NoSQL database should be publicly accessible and not be behind a firewall or secured in a virtual network. If it resides in a protected network, connect to it by using [Eventstream connector virtual network injection](../../streaming-connector-private-network-support-guide.md).
- If you don't have an eventstream, [create an eventstream](../../create-manage-an-eventstream.md). 


## Get connection details from the Azure portal

The following steps show the labels for the items you need to collect from the Azure portal. You always need the endpoint URI, in a format like `https://<account>.documents.azure.com:443/`, the primary key, and the database name and container ID you want to collect data for.

> [!NOTE]
> Azure Cosmos DB for NoSQL CDC uses the [latest version mode](/azure/cosmos-db/nosql/change-feed-modes?tabs=latest-version#latest-version-change-feed-mode) of the [Azure Cosmos DB change feed](/azure/cosmos-db/change-feed). It captures creates and updates and returns the latest version of each item. It doesn't capture deletes or intermediate updates between reads.


1. On the Azure portal page for your Azure Cosmos DB account, select **Keys** under **Settings** in the left navigation.

1. On the **Keys** page, copy the **URI** and **Primary key** values to use for setting up the eventstream connection.

   :::image type="content" border="true" source="media/azure-cosmos-db-cdc-source-prerequisites-connection-details/uri.png" alt-text="A screenshot of the URI and Primary key on the Azure Cosmos DB Keys page in the Azure portal.":::

1. On the Azure portal **Overview** page for your Azure Cosmos DB account, note the **Database** name and container **ID** you want to collect data for.

   :::image type="content" border="true" source="media/azure-cosmos-db-cdc-source-prerequisites-connection-details/containers.png" alt-text="A screenshot of the Containers listing for an Azure Cosmos DB NoSQL API account.":::

