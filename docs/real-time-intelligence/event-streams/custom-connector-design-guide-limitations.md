---
title: Custom stream connector design guidance and limitations
description: Learn design best practices for building Kafka Connect source connector plugins for Fabric Eventstream, common mistakes to avoid, and current custom stream connector limitations.
ms.topic: concept-article
ms.date: 12/13/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

# Custom stream connector design guidance and limitations

This article provides design guidance for building Kafka Connect source connector plugins for the Fabric Eventstream custom stream connector. It also lists common mistakes to avoid and the current limitations of the feature.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

## Design guidance for connector builders

The following guidance helps you make key design decisions when you build a connector plugin.

### Structured parsing vs. pass-through

A fundamental design decision for any connector plugin is whether to parse the source data into a structured `Schema` and `Struct`, or to pass raw bytes through. Base the decision on whether the source gives you structured data or messages. Your choice determines which data converter you use and which capabilities are available in the pipeline.

**Option A: Structured parsing (for structured sources)**

- The plugin reads structured data, such as database rows, parsed API responses, or files, and maps it into a Kafka Connect `Schema` and `Struct`.
- Set **Data converter component** to **JSON** (`JsonConverter`) to serialize the `Struct` as JSON onto the Kafka topic.
- Single message transforms (SMTs) can operate on the structured fields to rename, filter, mask, or route them. This capability applies to Kafka Connect in general and isn't available in the Fabric custom stream connector.
- Downstream consumers receive schema-aware data.
- The plugin requires parsing logic and must handle schema evolution.

**Option B: Pass-through (for message sources)**

- The plugin passes each message as the original `byte[]` without parsing it. Message sources, such as Event Hubs, Kafka, MQTT, and queues, store payloads as opaque bytes.
- Set **Data converter component** to **None** (`ByteArrayConverter`) to write raw bytes directly to the Kafka topic.
- The plugin implementation is simple and works with any payload format that Eventstream can process: JSON, CSV, or Avro.
- SMTs can't operate on the data, because there are no structured fields.
- Eventstream processes and routes JSON, CSV, and Avro payloads. For other formats, such as Protobuf, use option A and decode the data in the plugin. For details, see [Supported data formats](data-formats.md).

**Recommendation**: Use structured parsing for structured sources, such as databases and APIs whose responses you parse. Use pass-through for message sources. Messages that contain JSON are still messages: pass the bytes through, so that consumers get exactly the JSON that the producer wrote, without an extra envelope. Parse messages into a `Struct` only if the connector itself needs to reshape the data. Pass through only payloads in a format that Eventstream supports: JSON, CSV, or Avro. Decode other formats, such as Protobuf, into a `Struct`.

### Separation of concerns

Each component in the pipeline has a clear responsibility. Respect these boundaries:

- **Source connection and data fetching**: The connector plugin.
- **Field-level transformations**: In Kafka Connect, an SMT. The custom stream connector doesn't support SMTs, so use eventstream operators. Reshape data in the plugin only when the connector needs to.
- **Wire-format serialization**: The data converter, not the plugin. The custom stream connector doesn't support custom data converters yet.

For more information about each component, see [Custom stream connector Kafka Connect architecture](custom-connector-kafka-connect-overview.md).

### Offsets and delivery guarantees

Kafka Connect stores the offsets that your connector returns and gives them back after a restart, a pause and resume, or a configuration update. Eventstream delivers records at least once. After a failure or restart, some records might be delivered again. Design offsets so that the connector resumes right after the last delivered item:

- **Source partition**: Use a map that uniquely identifies an independent stream in the source, such as a table, shard, or queue. Keep it stable forever, because it's the key of the stored offset.
- **Source offset**: Use a map that holds a precise, resumable position in that stream, such as a sequence number, timestamp, or cursor. Use only string, number, or Boolean values.
- **Resume after a restart**: In `SourceTask.start()`, call `context.offsetStorageReader().offsets()` once with the source partitions assigned to the task to read their last committed offsets, and continue from those positions. If no offset exists, start from the beginning, from now, or from a configurable start position.
- **Duplicates**: Include an ID in each record so that downstream consumers can remove duplicates.
- **Filtered events**: Kafka Connect saves an offset only with a record that `poll()` returns. If your connector filters out events, let the next delivered record carry an offset that's already past the skipped events. Don't emit placeholder records only to move the offset, because every record reaches the eventstream.

A new source, including a source that uses a new package version, starts without saved offsets. If continuity matters, add a start-position setting to your connector.

### Runtime behavior

Several connectors and tasks share the same worker JVM. Follow these rules so that your connector stays responsive and reports problems clearly:

- **Constructors and `config()`**: Don't do I/O in constructors, static initializers, or `config()`. Eventstream loads the package in an isolated class loader and calls `config()` to read the settings.
- **`validate()`**: Report problems as errors on the matching `ConfigValue`, with messages that say what to fix. Never throw from `validate()`, and bound any connectivity check with a timeout.
- **`start()` and `stop()`**: Keep `start()` short. Make `stop()` idempotent, and release the threads, executors, and connections that `start()` created. `stop()` runs on a different thread than `poll()`.
- **`poll()`**: Return within seconds. Return `null` when there's no new data, after a short wait that `stop()` can interrupt. Fetch data in bounded batches.
- **Errors**: Throw `RetriableException` for transient errors, such as timeouts, throttling, or server errors, so that `poll()` is called again. Throw `ConnectException` with a clear message for permanent errors, such as bad credentials.
- **Acknowledgments**: For sources that need acknowledgments, such as queues, MQTT, or JMS, acknowledge a message in `SourceTask.commitRecord()` after it's written, not when you read it. Otherwise, a crash loses data.
- **Shared state**: Don't keep mutable static state, such as caches, clients, or counters.

### Data preview

If you set **Support data preview** to **Yes**, Eventstream runs your connector outside a normal deployment when users preview the data:

1. Eventstream validates the configuration, calls `start()`, and then calls `taskConfigs(1)`. The connector must return at least one task configuration.
1. One task starts with no saved offsets, like a new source.
1. Eventstream calls `poll()` until it gets 200 records or 1.5 MB, or until 15 seconds pass (3 seconds without new records).
1. Eventstream stops the task and the connector. It doesn't save offsets or call `commitRecord()`.

The preview shows each record value as JSON without a schema envelope, whatever you select for **Data converter component**. The events in the stream can look different. For example, with **JSON** (`JsonConverter`), each event includes the `schema` and `payload` envelope.

Support data preview only if this sequence is harmless for your source:

- Reading has no side effects. Don't support preview for sources where reading consumes, deletes, or acknowledges data, such as queues.
- The first poll returns data quickly. If a new connector starts at the current time or waits for new events, the preview is empty.
- Starting is cheap. Preview creates a connector and a task each time, so avoid expensive snapshots in `start()`.

### Common mistakes to avoid

| Mistake | Impact | Fix |
| --- | --- | --- |
| Including Kafka Connect plugin JARs, such as `connect-json`, in the plugin ZIP file | Plugin classes in the bundled JAR, such as `JsonConverter`, load from the package instead of the runtime, which can cause class loading conflicts such as `LinkageError`. | Set the scope of `connect-api` and `connect-json` to `provided` in the Maven `pom.xml` file. |
| Serializing to JSON inside the plugin and also selecting **JSON** (`JsonConverter`) | The data is encoded twice. `byte[]` values arrive as Base64 strings, and string values arrive as escaped JSON strings. | Either output a `Schema` and `Struct` and select **JSON** (`JsonConverter`), or output the serialized JSON as `byte[]` and select **None** (`ByteArrayConverter`). |
| Outputting a `Struct` or `String` value with **None** (`ByteArrayConverter`) | The connector fails with the error `Invalid schema type for ByteArrayConverter`. | Output the value as `byte[]` for **None**, or output a `Schema` and `Struct` and select **JSON** (`JsonConverter`). |
| Missing the `META-INF/services` file | Service-loader discovery can't find the plugin. Eventstream can still discover it through its fallback if the class name contains `Connector`. | Include `src/main/resources/META-INF/services/org.apache.kafka.connect.source.SourceConnector` with the fully qualified connector class name to avoid relying on fallback discovery. |
| Settings missing from the connector's `ConfigDef` | The settings don't appear in the connector settings designer. You have to add them manually after each upload, or users can't configure them. | Declare every setting that the connector reads in the `ConfigDef` that `config()` returns, with a type, a default, documentation, a group, and a display name. |
| I/O or exceptions in the constructor, static initializers, or `config()` of your connector class | During upload, Eventstream creates an instance of your `SourceConnector` class and calls `config()` to read its settings. If this code connects to a system, reads a file, or throws an exception, Eventstream skips the connector, so the upload fails. | In your `SourceConnector` class, use the constructor and static initializers only to set fields, and use `config()` only to return the `ConfigDef` with your settings. Move connections, file reads, and API calls to `start()`, which runs only when the source starts. |
| Offsets that ignore filtered events | After each restart, the connector rereads and refilters the same skipped events. This behavior costs time, and it's a problem if the filter isn't deterministic. | Make the `sourceOffset` of delivered records reflect the source position, for example the cursor of the last item read, including skipped items. Don't emit placeholder records, which users see as real events. |
| Not handling token expiry | The connector fails silently after the authentication token expires. | Implement proactive token refresh or reauthentication logic in the plugin. |
| Adding `transforms` or `transforms.*` keys to the source configuration | A `transforms` key makes the source fail with the error "Connector validation failed, please retry the request." Keys that start with `transforms.` have no effect. | Remove the keys. Do field-level changes in the connector plugin or with eventstream operators. |

## Known limitations and current support

The custom stream connector feature is actively evolving. The following limitations apply to the current release.

### Supported Kafka Connect components

You upload only the connector plugin to Fabric:

- **Connector plugin**: Supported for source connectors only (`SourceConnector` and `SourceTask`). Sink connector plugins aren't supported.
- **Single message transforms (SMTs)**: Not supported. Fabric doesn't run SMTs, either built-in ones or ones you write. If you bundle SMT classes with the connector plugin, the upload succeeds, but the SMTs don't run. A package that contains only SMTs fails to upload, because it has no source connector.
- **Data converter**: Built-in only. Select one with **Data converter component** in the **System settings** when you [design the connector settings](custom-connector-upload-manage.md#design-the-connector-settings). If you bundle a custom converter with the connector plugin, the upload succeeds, but Fabric doesn't use it. A package that contains only a converter fails to upload. For details, see [Data converter support](#data-converter-support).

### Data converter support

In the system settings, select the data converter with **Data converter component**:

- **JSON** (`JsonConverter`): Available. Suitable for connector plugins that output structured data as a Kafka Connect `Schema` and `Struct`. Each event value is written as `{"schema":...,"payload":...}`. To write only the payload, add `value.converter.schemas.enable` with the value `false` in **Configurations**.
- **None** (`ByteArrayConverter`): Available and the default. Suitable for connector plugins that output raw bytes that pass through unchanged, such as JSON, CSV, or Avro messages from MQTT or other message sources.

  :::image type="content" source="./media/custom-connector-design-guide-limitations/data-converter-none.png" alt-text="Screenshot that shows the System settings pane with the Data converter component set to None." lightbox="./media/custom-connector-design-guide-limitations/data-converter-none.png":::

- **Custom data converters**: Not supported. You can use only the two built-in converters, **JSON** (`JsonConverter`) and **None** (`ByteArrayConverter`). If you bundle a custom converter with the connector plugin, the upload succeeds, but Fabric doesn't use it. A package that contains only a converter fails to upload, because it has no source connector. Don't set `value.converter` to a converter class that you bundle. If your source data requires a different serialization format, convert it inside the connector plugin. Output a `Schema` and `Struct` for **JSON**, or a `byte[]` in JSON, CSV, or Avro format for **None**.

The data converter applies only to record values. Eventstream always serializes record keys as JSON with a schema, whatever data converter you select.

### Connector package constraints

- **One connector per custom stream connector item**: Each uploaded package must contain exactly one connector plugin, which means one connector class. Multiple connector classes in a single package aren't supported.
- **JAR file names**: JAR files can be at the root of the ZIP file or in folders. Give each JAR file a unique name. If two JAR files have the same name, only one of them is kept. If the connector JAR is the one that's dropped, the upload fails.

### Package versions and Real-Time hub

- **Package version of a source**: An existing source can't switch to a new package version. To use a new version, add a new source. For more information, see [How package versions work](custom-connector-upload-manage.md#how-package-versions-work).
- **Version usage**: The custom stream connector item doesn't show which eventstreams use each package version. To see the version that a source uses, check the **Details** tab of the source in the eventstream.
- **Real-Time hub**: Changes to a connector's icon or description in the custom stream connector item don't appear in Real-Time hub.

### Configuration and UI

Eventstream extracts the connector's properties from its `ConfigDef` and lists them in the connector settings designer.

> [!IMPORTANT]
> Declare every setting that the connector reads in the `ConfigDef` that `config()` returns. Settings that the `ConfigDef` doesn't declare don't appear in the designer, and you have to add them manually for each package version. If `config()` throws an exception, Eventstream can't discover the connector, and the upload fails.

To design a configuration experience that users can complete without reading your code:

- Define every key in `ConfigDef` with a type, a default, documentation, a group, and a display name, so that the designer starts from useful values.
- Group related settings, such as authentication, source, and advanced settings, and put the most important settings first.
- Write a clear description in the `documentation` of each key in `ConfigDef`, explaining the expected value and format. Eventstream uses it as the setting's tooltip in the designer, and users see it when they configure the connector. You can edit the tooltip in the designer with **Include a tooltip**.
- Mark settings as required only when the connector can't start without them, and give the other settings sensible defaults.
- Use a select type for settings with a fixed set of values, such as an authentication mode.
- Set the **Default value** of the `topic` setting and the endpoint and credential settings to system variables, such as `${es_topic}`, `${server}`, and `${password}`, so that users don't type secrets or topic names.
- Don't define or rely on keys that the Eventstream runtime sets: `name`, `connector.class`, `tasks.max`, `key.converter*`, `value.converter*`, `header.converter*`, `transforms*`, `predicates*`, `errors.*`, `topic.creation.*`, `producer.override.*`, `consumer.override.*`, `admin.override.*`, and `azure.connector.*`. The supported exceptions are `tasks.max`, `value.converter.schemas.enable`, and `value.converter.decimal.format`, which users can override in **Configurations**, and `value.converter` set to `org.apache.kafka.connect.json.JsonConverter` for sources that you create with the REST API. For details, see [Optional service settings](add-custom-stream-connector.md#optional-service-settings).

Settings don't carry over between package versions. Design them again after each upload. For a description of the designer, see [Design the connector settings](custom-connector-upload-manage.md#design-the-connector-settings).

### Runtime resources

- **Tasks**: Eventstream creates each custom stream connector with `tasks.max` set to `1`, on a single worker. Users can add `tasks.max` in **Configurations** to run more tasks, but all tasks share the same worker. More tasks help I/O-bound sources, not CPU-bound ones.
- **Worker resources**: Each worker currently has 1 CPU, 4 GB of memory with a 3-GB JVM heap, and 64 MiB of writable temporary storage. These limits might change. Stream data instead of buffering whole datasets in memory or on disk.
- **Event size**: Eventstream rejects events that are larger than the eventstream's maximum event size, which covers the key, value, and headers. The default maximum event size is 5 MB. Keep records well below this limit, and split or trim large payloads.

### Networking

Private network access is supported through the streaming virtual network data gateway. If your source is in a private network, such as a virtual network or an on-premises network, configure the streaming virtual network data gateway when you add the custom stream connector to your eventstream. This gateway enables connectivity between Eventstream and your source system. For more information, see [Create and manage streaming virtual network data gateway](create-manage-streaming-virtual-network-data-gateways.md).

If you enable outbound access protection for the workspace, it might block custom stream connector sources. For more information, see [Workspace outbound access protection for Eventstream](../../security/workspace-outbound-access-protection-eventstream.md).

## Related content

- [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md)
- [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md)
- [Apache Kafka Connect documentation](https://kafka.apache.org/documentation/#connect_overview)
- [Kafka Connect connector development guide](https://kafka.apache.org/documentation/#connect_development)
- [Confluent Kafka Connect concepts](https://docs.confluent.io/platform/current/connect/concepts.html)
- [Kafka Connect deep dive: converters and serialization explained](https://www.confluent.io/blog/kafka-connect-deep-dive-converters-serialization-explained/)
