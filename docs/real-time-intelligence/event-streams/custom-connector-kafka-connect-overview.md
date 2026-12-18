---
title: Custom stream connector Kafka Connect architecture
description: Learn how Kafka Connect connector plugins, single message transforms, and data converters work together when you build a custom stream connector for Fabric Eventstream.
ms.topic: concept-article
ms.date: 12/13/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

# Custom stream connector Kafka Connect architecture

This article describes the Apache Kafka Connect architecture as it applies to the Microsoft Fabric Eventstream custom stream connector. It's for engineers, customers, and partners who build Kafka Connect source connector plugins to upload to Fabric.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

By using the custom stream connector, you can upload your own Kafka Connect connector plugin to Fabric and add it as a source in an eventstream. The Eventstream backend Kafka Connect cluster deploys and runs the plugin automatically. It uses the built-in data converter that you select for **Data converter component** when you design the connector settings: **JSON** (`JsonConverter`) or **None** (`ByteArrayConverter`).

## Kafka Connect overview

Apache Kafka Connect is a framework for streaming data between Apache Kafka and external systems. It provides a standardized plugin architecture with three extensible component types. Each component type serves a distinct purpose in the data pipeline.

Kafka Connect handles runtime orchestration, including task scheduling, offset management, fault tolerance, and configuration. Plugin developers can focus on the integration logic for their data source or destination. For more information, see the [Kafka Connect documentation](https://kafka.apache.org/documentation/#connect_overview).

## Kafka Connect components

A Kafka Connect data pipeline has three main component types: a connector plugin, optional single message transforms (SMTs), and a data converter. You develop and package each one independently.

In the Eventstream custom stream connector, you upload only the connector plugin. You can't upload SMT or data converter packages to Fabric. Eventstream provides the data converter.

### Connector plugin (required)

The connector plugin is the core component that fetches data from, or writes data to, the external system. It contains a connector class that extends the `SourceConnector` or `SinkConnector` abstract class, and task classes that copy the data. A source connector plugin produces `SourceRecord` objects. Kafka Connect allows any Kafka Connect data type as a record value. In Eventstream, output either a `Schema` and `Struct` or the original `byte[]`. For Eventstream, you package the plugin as a ZIP file that contains the connector JAR and all runtime dependencies.

> [!NOTE]
> The Eventstream custom stream connector doesn't currently support sink connectors.

### Single message transform (not supported in Eventstream)

A single message transform (SMT) implements the `Transformation<R>` interface. It provides per-record transformations, such as renaming fields, filtering records, routing records to different topics, and masking sensitive data. You configure SMTs when you deploy a connector instead of coding them into the plugin. Kafka Connect includes many built-in SMTs.

> [!IMPORTANT]
> The Eventstream custom stream connector doesn't support SMTs. You can't upload a custom SMT package to Fabric or configure built-in SMTs.

### Data converter (built-in only in Eventstream)

The data converter implements the `Converter` interface. It converts records between the Kafka Connect record value (`Schema` and `Struct`, or `byte[]`) and the byte array wire format stored on Kafka topics. Source connectors use the converter to serialize records, and sink connectors use it to deserialize records. Every connector must use a data converter, which you configure with the `key.converter` and `value.converter` properties.

Eventstream provides two built-in converters. In the connector settings designer, each one appears as an option for **Data converter component**:

- **JsonConverter** (`org.apache.kafka.connect.json.JsonConverter`), the **JSON** option: Serializes a Kafka Connect `Struct` to JSON, with an optional embedded schema. It's the recommended default for connectors that parse source data into a structured `Schema` and `Struct`.
- **ByteArrayConverter** (`org.apache.kafka.connect.converters.ByteArrayConverter`), the **None** option: Passes raw bytes through unchanged. Use it when the plugin outputs raw byte arrays in a format that Eventstream can process, such as JSON, CSV, or Avro messages.

:::image type="content" source="./media/custom-connector-kafka-connect-overview/data-converter-pipeline.png" alt-text="Diagram that shows a streaming source sending data to a Kafka connector plugin, which passes either an internal object (Schema and Struct) or a byte array to a predefined data converter, JsonConverter or ByteArrayConverter, that outputs JSON." lightbox="./media/custom-connector-kafka-connect-overview/data-converter-pipeline.png":::

If the source data uses a format that Eventstream can't process, such as Protobuf, decode it in the connector plugin, and output a Kafka Connect `Schema` and `Struct` with **JSON** (`JsonConverter`). For the formats that Eventstream can process, see [Supported data formats](data-formats.md).

> [!IMPORTANT]
> The Eventstream custom stream connector doesn't support custom data converters. You can't upload a data converter package to Fabric. Select one of the built-in converters: **JSON** (`JsonConverter`) or **None** (`ByteArrayConverter`).

### Source connector data flow

For a source connector, data flows through the three components in this order:

```text
External system
       |
       v
  [Connector plugin]    Fetches data and builds a SourceRecord (Struct or byte[])
       |
       v
  [SMT] (optional)      Applies per-record transforms (not supported in Eventstream)
       |
       v
  [Data converter]      Serializes the record to the wire format (JSON or bytes)
       |
       v
  Kafka topic           Stores serialized byte arrays
```

### Sink connector data flow (not supported in Eventstream)

For a sink connector, the flow is reversed:

```text
Kafka topic
       |
       v
  [Data converter]      Deserializes byte arrays to Schema and Struct
       |
       v
  [SMT] (optional)      Applies per-record transforms
       |
       v
  [Connector plugin]    Writes data to the external system
       |
       v
External system
```

## Connector plugin details

The connector plugin is the core component that you build. It implements the integration logic for the external data source or destination.

### Key responsibilities

A source connector plugin splits its work between two classes:

- The connector class, which extends `SourceConnector`, validates the configuration and splits the work into one or more tasks. It doesn't copy data itself.
- The task class, which extends `SourceTask`, does the data work. Kafka Connect calls its `poll()` method repeatedly, and each call returns a list of `SourceRecord` objects.

Together, these classes are responsible for these tasks:

- Connect to the external system, including authenticating and establishing the connection.
- Fetch or receive data from the source by polling, streaming, or subscribing to change data capture (CDC).
- Parse the source's native data format into the Kafka Connect internal representation (`Schema` and `Struct`), or forward the bytes.
- Build `SourceRecord` objects with the parsed data, topic routing, and offset metadata.
- Handle errors, retries, and authentication token refresh.

### What the connector plugin doesn't do

A connector plugin doesn't handle these tasks:

- It doesn't usually convert records to the bytes that are stored on the Kafka topic and that Eventstream receives. The data converter does this work. For example, `JsonConverter` turns a `Struct` into JSON. An exception is a plugin that outputs JSON as `byte[]`, such as original JSON messages from the source or JSON that the plugin builds, for **None** (`ByteArrayConverter`) to pass through unchanged.
- It doesn't perform field-level transformations, such as renaming, masking, or filtering. SMTs do this work.
- It doesn't create topics or choose partitions. In Eventstream, the eventstream topic already exists, and the partition is assigned from the record key.

### Output boundary: SourceRecord

The connector plugin's output boundary is the `SourceRecord` object. Each `SourceRecord` contains these fields:

- **topic**: The target Kafka topic name.
- **kafkaPartition**: The target partition. In Eventstream, always set it to `null`, because the eventstream owns the partition count. To keep related records in order, give them the same record key.
- **keySchema** and **key**: The record key schema and value, which is often a string ID.
- **valueSchema** and **value**: The record value schema and data. In Eventstream, use a `Schema` and `Struct` for **JSON** (`JsonConverter`), or the original `byte[]` for **None** (`ByteArrayConverter`).
- **sourcePartition**: A map that identifies the data source, used for offset tracking.
- **sourceOffset**: A map with the current position in the data stream, used to resume after a restart.
- **timestamp** (optional): The record timestamp.
- **headers** (optional): Record headers.

Kafka Connect records are independent of any wire format. The data converter handles the final serialization to bytes.

### Common built-in SMTs (not supported in Eventstream)

In Kafka Connect, you can configure these built-in SMTs at deployment time without writing code. The Eventstream custom stream connector doesn't support them.

- **InsertField**: Adds a field with a static value or metadata, such as a timestamp or topic name.
- **ReplaceField**: Includes, excludes, or renames specific fields.
- **MaskField**: Replaces field values with a valid empty value for the type, such as `0` or an empty string, or with a custom replacement. For example, use it to mask personal data.
- **ValueToKey**: Replaces the record key with a new key that's built from fields in the value.
- **TimestampRouter**: Modifies the target topic based on the record timestamp.
- **RegexRouter**: Modifies the target topic by using a regular expression replacement.
- **Flatten**: Flattens nested structs into dot-notation field names.
- **Filter**: Drops records that match, or don't match, a condition.

In Kafka Connect, you can also build custom SMTs that implement the `Transformation<R>` interface. The Eventstream custom stream connector doesn't support custom SMTs.

### Data converter configuration

You can configure data converter settings at two levels:

- **Worker level** (`connect-distributed.properties`): Sets the default converter for all connectors that run on the Kafka Connect worker.
- **Connector level** (per-connector JSON or properties): Overrides the worker default for a specific connector instance.

In the custom stream connector settings designer, set **Data converter component** to **JSON** (`JsonConverter`) or **None** (`ByteArrayConverter`) based on the data format the connector plugin produces: a `Schema` and `Struct`, or the original `byte[]`. Fabric sets the connector's `value.converter` from your selection. Connector plugin developers don't need to configure the converter, because Fabric handles it.

- **JSON**: Fabric sets `value.converter` to `JsonConverter` with schemas enabled. Each event value is written as `{"schema":...,"payload":...}`. To write only the payload, add the connector setting `value.converter.schemas.enable` with the value `false`.
- **None**: Fabric uses `ByteArrayConverter` and writes the record value's `byte[]` to the eventstream topic unchanged, with no schema added. The connector must emit `byte[]` values.

Record keys always use JSON with a schema.

## Data format at each pipeline stage

Understanding the data format at each stage helps you debug problems and decide where specific logic belongs.

- **External system**: The source-native format, which varies by system. Examples include Avro binary from the Salesforce Pub/Sub API, JSON from REST APIs, JDBC result sets from databases, and raw binary from MQTT.
- **Connector plugin output**: The value of each `SourceRecord`, in one of two forms. The form you choose determines the data converter you select in Fabric.
  - **Schema and Struct** (structured output): The plugin parses the source data into typed fields. For example, `Struct{ id="001...", Name="Acme", Active=true }` with a schema that describes each field's name and type. Set **Data converter component** to **JSON** (`JsonConverter`) for this form.
  - **Original byte[]** (pass-through): The plugin forwards the message bytes unchanged, with no schema. Set **Data converter component** to **None** (`ByteArrayConverter`) for this form.
- **After SMT**: The same record, possibly modified. Fields might be renamed, added, or removed, or records might be filtered out. This stage applies to Kafka Connect in general and isn't available in the Fabric custom stream connector.
- **After data converter**: The `byte[]` wire format.
  - With `JsonConverter`, a `Struct` becomes `{"schema":{...},"payload":{...}}`. Eventstream includes the schema by default.
  - With `ByteArrayConverter`, raw bytes pass through unchanged, with no schema added.
- **Kafka topic**: A `byte[]` key and a `byte[]` value, stored as serialized bytes. The format depends entirely on the converter you use.

> [!IMPORTANT]
> The plugin output and the data converter must match. If the plugin outputs a `Struct` or string value and **Data converter component** is **None** (`ByteArrayConverter`), the connector fails with the error `Invalid schema type for ByteArrayConverter`. If the plugin outputs raw bytes and **Data converter component** is **JSON** (`JsonConverter`), the data arrives in Eventstream as Base64 strings.

## Related content

- [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md)
- [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md)
- [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md)
- [Add a custom stream connector to an eventstream](add-custom-stream-connector.md)
