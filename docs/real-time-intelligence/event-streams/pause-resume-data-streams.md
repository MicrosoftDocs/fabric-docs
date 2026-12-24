---
title: Activate and Deactivate Data Streams in Fabric Eventstream
description: Activate or deactivate eventstream sources and destinations in Microsoft Fabric, and choose where data streaming starts when you activate a node again.
author: AliciaLiMicrosoft
ms.author: ali
ms.reviewer: xujiang1
ms.topic: how-to
ms.date: 12/23/2026
ms.search.form: Pause and Resume
ai-usage: ai-assisted
---

# Activate and deactivate data streams

[!INCLUDE [select-view](./includes/select-view.md)]

You can deactivate eventstream sources and destinations to stop data from flowing, and activate them again when you're ready. When you activate a node, you choose where data streaming starts: from when streaming was last stopped, from now, or from a custom time.

You can activate or deactivate data streams in two ways:

- **All nodes at once**: Use **Activate all** or **Deactivate all** on the **Home** toolbar.
- **One node at a time**: Select a source or destination, and then use the **Status** toggle on the right pane.

## Node status

Each source and destination shows one of the following statuses:

| Status | Description |
|---|---|
| Active | The node is active, and data is flowing in or out of the eventstream. |
| Inactive | The node is inactive, and no data is flowing in or out of the eventstream. |
| Loading | The node is being activated or deactivated. |
| Error | The node stopped because of an error. |
| Warning | The node is running but has issues. Data is still flowing. |

## Activate or deactivate all nodes

To stop data flow for every supported source and destination at once, select **Deactivate all** on the **Home** toolbar. To start it again, select **Activate all**.

:::image type="content" source="./media/pause-resume-data-streams/activate-all-toolbar.png" alt-text="Screenshot that shows the Deactivate all and Activate all buttons on the Home toolbar of an eventstream.":::

Nodes that don't support activate and deactivate keep running. For the list, see [Supported sources and destinations](#supported-sources-and-destinations).

## Activate or deactivate a single node

1. In **Live** view, select the source or destination.
1. On the right pane, use the **Status** toggle to deactivate or activate the node.

   :::image type="content" source="./media/pause-resume-data-streams/node-status-toggle.png" alt-text="Screenshot that shows a selected source node and the Status toggle set to Active on the right pane." lightbox="./media/pause-resume-data-streams/node-status-toggle.png":::

When you activate a node, choose where data streaming starts:

| Option | Data streaming starts |
|---|---|
| When streaming was last stopped | From the point where streaming stopped. |
| Now | From the current time. Events that arrived while the node was inactive are skipped. |
| Custom time | From a time that you choose. |

The available options depend on the node. Nodes that don't support activate and deactivate still show **Status**, but the toggle is unavailable. For details, see [Supported sources and destinations](#supported-sources-and-destinations).

## Choose a start time when you first publish

When you publish a new eventstream, data ingestion and data routing both start from **Now**. Ingestion can start before routing is ready, so some early events might reach the eventstream but not the destination. For example, with a database CDC source, part of the initial snapshot might stay in the eventstream without being routed.

To make sure the destination receives these early events:

1. When you add an **Eventhouse (Event processing before ingestion)** or **Lakehouse** destination, clear **Activate ingestion** after you add the data source.

   :::image type="content" source="media/add-destination-kql-database/untick-activate.png" alt-text="Screenshot that shows the Eventhouse destination settings with Activate ingestion cleared." lightbox="media/add-destination-kql-database/untick-activate.png":::

1. Publish the eventstream.
1. Activate the destination, and select **Custom time** with a time before you published, so the early events are routed.

   :::image type="content" source="media/add-destination-kql-database/resume-kusto.png" alt-text="Screenshot that shows the activation options for an Eventhouse destination with Custom time selected." lightbox="media/add-destination-kql-database/resume-kusto.png":::

<a name="activating-or-deactivating-a-node-using-the-switch-toggle"></a>

## Supported sources and destinations

The following table lists which sources and destinations support activate and deactivate, and the start time options for each.

| Node | Type | Supports activate and deactivate | Start time options |
|---|---|---|---|
| Azure Data Explorer Database (preview) | Source | Yes | - When streaming was last stopped |
| Azure Event Hubs | Source | Yes | - When streaming was last stopped<br>- Now<br>- Custom time |
| Azure Event Grid Namespace | Source | No |  |
| Azure Service Bus | Source | Yes | - When streaming was last stopped |
| Azure IoT Hub | Source | Yes | - When streaming was last stopped<br>- Now<br>- Custom time |
| Sample Data | Source | Yes | - Now |
| Real-time weather | Source | Yes | - When streaming was last stopped |
| Azure SQL Database CDC | Source | Yes | - When streaming was last stopped |
| PostgreSQL Database CDC | Source | Yes | - When streaming was last stopped |
| Oracle Database CDC (preview) | Source | Yes | - When streaming was last stopped |
| MongoDB CDC | Source | Yes | - When streaming was last stopped |
| HTTP (preview) | Source | Yes | - When streaming was last stopped |
| MySQL Database CDC | Source | Yes | - When streaming was last stopped |
| Azure Cosmos DB CDC | Source | Yes | - When streaming was last stopped |
| SQL Server on VM DB CDC | Source | Yes | - When streaming was last stopped |
| Azure SQL Managed Instance CDC | Source | Yes | - When streaming was last stopped |
| Google Cloud Pub/Sub | Source | Yes | - When streaming was last stopped |
| Amazon Kinesis Data Streams | Source | Yes | - When streaming was last stopped |
| Confluent Kafka | Source | Yes | - When streaming was last stopped |
| Apache Kafka | Source | Yes | - When streaming was last stopped |
| Amazon MSK Kafka | Source | Yes | - When streaming was last stopped |
| Custom endpoint | Source | No |  |
| Fabric Workspace events source | Source | No |  |
| Fabric OneLake events | Source | No |  |
| Fabric Job events | Source | No |  |
| Fabric capacity overview events (preview) | Source | No |  |
| Azure Blob storage | Source | No |  |
| MQTT (preview) | Source | Yes | - When streaming was last stopped |
| Cribl | Source | No |  |
| Solace PubSub+ | Source | Yes | - When streaming was last stopped |
| Lakehouse | Destination | Yes | - When streaming was last stopped<br>- Now<br>- Custom time |
| Eventhouse (Event processing before ingestion) | Destination | Yes | - When streaming was last stopped<br>- Now<br>- Custom time |
| Custom endpoint | Destination | No |  |
| Eventhouse (Direct Ingestion) | Destination | No |  |
| Fabric Activator (preview) | Destination | Yes | - When streaming was last stopped<br>- Now<br>- Custom time |
| Derived stream | Destination | Yes | - When streaming was last stopped<br>- Now<br>- Custom time |

## Related content

- [Manage an eventstream](manage-eventstream.md)
- [Configure eventstream settings](configure-settings.md)
- [Capacity consumption for eventstreams](monitor-capacity-consumption.md)
