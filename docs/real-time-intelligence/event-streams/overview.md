---
title: Microsoft Fabric Eventstreams Overview
description: Learn how eventstreams can help you capture, transform, and route real-time events to various destinations in Microsoft Fabric.
ms.reviewer: xujiang1
ms.topic: concept-article
ms.custom: sfi-image-nochange
ms.date: 12/21/2026
author: AliciaLiMicrosoft
ms.author: ali
ms.search.form: Eventstream Overview
ai-usage: ai-assisted
---

# Overview of Microsoft Fabric eventstreams

Microsoft Fabric eventstreams is a fully managed, real-time event streaming service in Fabric Real-Time Intelligence. It brings events from Azure services, your own Kafka clusters, other clouds, databases, public data feeds, and Fabric itself into Fabric, transforms them in flight, and routes them to Fabric destinations or exposes them through endpoints that external applications can consume, without writing code or provisioning infrastructure. Each eventstream is backed by Azure Event Hubs and provides an Apache Kafka endpoint, so existing Kafka applications can send and consume events by updating only their connection settings. Organizations use eventstreams to build real-time pipelines for IoT telemetry, change data capture (CDC) from operational databases, application events, and Fabric system events, and to deliver them to Eventhouse, Lakehouse, and Activator for real-time analytics and action.

## At a glance

| Attribute | Details |
|---|---|
| Service type | Fully managed event streaming in Fabric |
| Protocols | Event Hubs, AMQP 1.0, and Apache Kafka |
| Sources | More than 35 native connectors |
| Processing | No-code transformations and SQL operator |
| Destinations | Eventhouse, Lakehouse, Activator, Spark Notebook (preview), business events, derived streams, and custom endpoints |
| Maximum message size | 5 MB by default. You can raise it to 20 MB on the **Event Size** tab of the eventstream settings. For more information, see [Event size](configure-settings.md#event-size). |
| CU consumption | Billed to your Fabric capacity. For meters and rates, see [Capacity consumption for eventstreams](monitor-capacity-consumption.md). |

## Bring events into Fabric

Eventstreams provide source connectors to fetch event data from various sources.

[!INCLUDE [supported-sources](./includes/supported-sources.md)]

You can also use an [Azure Event Hubs shortcut (preview)](event-hubs-shortcuts-overview.md) to make a customer-owned event hub the default stream of an eventstream, without copying its data into Eventstreams. Shortcuts have separate approval, topology, and networking requirements.

If a built-in connector isn't available for your source, use a custom stream connector (preview) to bring your own Kafka Connect source connector plugin. Upload the package to a custom stream connector item, and then add the connector to an eventstream like a built-in connector. For more information, see [Custom stream connector overview](./custom-connector-overview.md).

### Send events by using the Apache Kafka protocol

The Fabric eventstreams feature offers an Apache Kafka endpoint, so you can connect and consume streaming events through the Kafka protocol. If your application already uses the Apache Kafka protocol to send or receive streaming events with specific topics, you can easily connect it to your eventstream. Just update your connection settings to use the Kafka endpoint provided in your eventstream.

The Fabric eventstreams feature is associated with Azure Event Hubs, a fully managed cloud-native service. When you create an eventstream, an event hub namespace is automatically created for you. An event hub is allocated to the default stream without requiring any provisioning configurations. To learn more about the Kafka-compatible features in Azure Event Hubs, see [What is Azure Event Hubs for Apache Kafka?](/azure/event-hubs/azure-event-hubs-kafka-overview).

To learn more about how to obtain the Kafka endpoint details for sending events to an eventstream, see [Add a custom endpoint or custom app source to an eventstream](./add-source-custom-app.md). For information about consuming events from an eventstream, see [Add a custom endpoint or custom app destination to an eventstream](./add-destination-custom-app.md).

## Process events

The eventstream canvas shows the end-to-end flow of your events, from sources, through transformations, to destinations.

The no-code event processor editor lets you filter, reshape, aggregate, group, union, expand, and join events by dragging operators onto the canvas. For the full list of operators, see [Process event data by using the event processing editor](process-events-using-event-processor-editor.md#supported-operators).

In addition to the no-code transformations, eventstreams support a [SQL operator](process-events-using-sql-code-editor.md) for code-first stream processing. Use the SQL operator to define custom transformation logic by using SQL expressions, including windowing, joins, and aggregations. You can choose between no-code transformations and SQL-based authoring within an eventstream to build complex streaming logic.

You can apply transformations before any destination. You can also add a derived stream in the path to stage the transformed events. For more information, see [Add a derived stream destination](add-destination-derived-stream.md).

## Route events to destinations

The Fabric eventstreams feature supports sending data to the following supported destinations.

[!INCLUDE [supported-destinations](./includes/supported-destinations.md)]

You can attach multiple destinations in an eventstream to simultaneously receive data from your eventstreams without the eventstreams interfering with each other.

:::image type="content" source="./media/overview/multiple-destinations.png" alt-text="Screenshot of an overview of an eventstream item with multiple destinations." lightbox="./media/overview/multiple-destinations.png" :::

## Work with schemas

Eventstreams can ingest events with or without a defined schema. Use the following capabilities to define, validate, and evolve the structure of your streaming data.

### Choose an eventstream experience

When you create a new eventstream, you can choose between two experiences:

- **Existing eventstream experience.** The eventstream capabilities available today continue to work as before. See [Create an Eventstream in Microsoft Fabric](./create-manage-an-eventstream.md).
- **Schema-aware eventstream (Preview).** An opt-in experience for ingesting, understanding, and processing schematized and unschematized events. It includes enhanced data preview, the Classifier workflow, Event SchemaSet integration, and mixed processing for schematized, classified, and untyped events. See [Create a schema-aware Eventstream (Preview)](./create-schema-aware-eventstream.md).

To compare the capabilities and decide whether to opt in, see [Schema-aware Eventstreams overview (Preview)](./schema-aware-eventstreams-overview.md).

### Schema Registry

Register, import, version, and compare schemas centrally by using generally available event schema sets. For more information, see [Schema Registry overview](../schema-sets/schema-registry-overview.md).

### Analytics-ready CDC streams with DeltaFlow (preview)

DeltaFlow transforms raw Change Data Capture (CDC) events from your operational databases into analytics-ready streaming data.

- **Analytics-ready event shape**: CDC events are transformed into a tabular format that reflects the source table structure. You can then write straightforward analytics queries using tools like Kusto Query Language (KQL) without first parsing nested Debezium JSON payloads.
- **Automatic schema registration**: DeltaFlow autodiscovers source table schemas and registers them with the Fabric Schema Registry.
- **Automatic destination table management**: When you route DeltaFlow-enabled streams to a supported destination such as an eventhouse, destination tables are automatically created and managed to match the source table schema.
- **Schema evolution handling**: When source database tables change (for example, new columns are added or new tables are created), DeltaFlow automatically detects the changes, updates registered schemas, and adjusts destination tables accordingly.

DeltaFlow is available with the [Azure SQL Database CDC](./add-source-azure-sql-database-change-data-capture.md), [Azure SQL Managed Instance CDC](./add-source-azure-sql-managed-instance-change-data-capture.md), [SQL Server on VM CDC](./add-source-sql-server-change-data-capture.md), and [PostgreSQL Database CDC](./add-source-postgresql-database-change-data-capture.md) sources. To use it, choose **Analytics-ready events & auto-updated schema** during the schema handling step when you set up the CDC source. For details, see [DeltaFlow output transformation](./delta-flow-output-transformation.md).

### Deserialize events with Confluent Schema Registry

When you ingest data from Confluent Cloud for Apache Kafka, eventstreams can use Confluent Schema Registry (preview) to deserialize schema-encoded messages, improving interoperability with Confluent-based streaming ecosystems.

## Operational and security capabilities

Eventstreams provide controls for secure connectivity and operational management:

- **Network security**: Traffic between eventstreams and Fabric-native sources and destinations, such as Fabric events, sample data, Lakehouse, Eventhouse, and Activator, stays inside Fabric and is secure by default. To connect to external systems in private networks, choose the feature that matches the direction of the traffic:
  - **Streaming connector virtual network injection**: Pull data from sources in a private network, such as Apache Kafka, Amazon Kinesis, Google Pub/Sub, MQTT, or database CDC sources in another cloud or on-premises. You inject the streaming connector into an Azure virtual network that you prepare. For more information, see [Streaming connector private network support overview](streaming-connector-private-network-support-overview.md).
  - **Managed private endpoints**: Connect to Azure Event Hubs (Basic feature level) and Azure IoT Hub when public access is disabled or restricted by firewall rules. For more information, see [Connect to Azure resources securely using managed private endpoints](set-up-private-endpoint.md).
  - **Tenant and workspace private links**: Restrict inbound access to your eventstreams, such as custom endpoint traffic, to approved Azure virtual networks. For more information, see [Secure inbound connections with Tenant and Workspace Private Links](set-up-tenant-workspace-private-links.md).

  To choose the right option, see [Choose the right network security feature for Eventstream](choose-the-right-network-security-feature.md).
- **Activate and deactivate controls**: Many sources and destinations, as well as derived streams, support activate and deactivate. You can temporarily stop a node without affecting other paths in the eventstream, and then activate it again from where it stopped or from a time you choose. For the list of supported nodes, see [Activate and deactivate data streams](pause-resume-data-streams.md).

## Limitations

Fabric eventstreams have the following general limitations. Before you work with eventstreams, review these limitations to ensure that they align with your requirements.

| Limit | Value |
| ----- | --------- |
| Maximum retention period of event data | 90 days |
| Event delivery guarantees | At least once |

- At-least-once delivery means a destination can receive the same event more than once, for example after a retry. Design downstream processing to handle duplicates.
- To change how long events are kept, see [Retention](configure-settings.md#retention).

## Related content

- [Create an eventstream in Microsoft Fabric](./create-manage-an-eventstream.md)
- [Add and manage eventstream sources](add-manage-eventstream-sources.md)
- [Configure eventstream settings](configure-settings.md)
- [Capacity consumption for eventstreams](monitor-capacity-consumption.md)
