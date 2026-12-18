---
title: "Fabric Eventstream: Supported Data Formats"
description: Learn how Fabric Eventstream supports JSON, CSV, Avro, and text-based formats for event ingestion, transformation, and routing to various destinations.
#customer intent: As a data engineer, I want to understand the data formats supported by Fabric Eventstream so that I can ensure compatibility with my event payloads.
author: AliciaLiMicrosoft
ms.author: ali
ms.reviewer: ali
ms.date: 12/18/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Data formats supported by Fabric Eventstream 
Fabric Eventstream supports multiple data formats for input event payloads. This document outlines the supported formats – JSON, CSV, Avro, and several text-based formats – and explains how each format is handled in Eventstream. It also details when the Eventstream operator can be used to process data and which destinations each format can be routed to. The formats are categorized as follows: 

- **Natively supported formats (JSON, CSV, Avro)**: Fully supported by Eventstream for ingestion, transformation, and routing. You can route events in these formats to all destinations.
- **Direct ingestion text formats**: Additional plain text formats (for example, `PSV`, `TSV`) that Eventstream can ingest directly into Eventhouse or forward to custom endpoints. Eventstream doesn't parse these formats, so no transformations are supported. These formats aren't supported for Lakehouse or Activator destinations.
- **Pass-through formats**: Any other format can be passed through unparsed from source to a custom endpoint destination. You can ingest these formats into Eventstream with connector, but can't route these formats to Eventhouse, Lakehouse, or Activator.

> [!NOTE]
> **Schema-aware Eventstreams (Preview)** provide a unified processing
> experience for schematized and unschematized events. Schematized, classified,
> and untyped events can coexist in the same Eventstream. For more information,
> see
> [Schema-aware Eventstreams overview (Preview)](./schema-aware-eventstreams-overview.md).

## Natively supported formats: JSON, CSV, Avro 
Eventstream natively supports JSON, CSV, and Avro event payloads. The Eventstream operator can parse these formats, enabling transformations and full processing. You can deliver events in these formats to **all destinations** – Eventhouse, Activator, Lakehouse, and custom endpoints – without restrictions. 

### JSON 
Eventstream supports JSON (JavaScript Object Notation) event payloads in the typical form of newline-delimited text files. Each event can be a JSON object, and you can separate multiple JSON objects with newline characters (`\n` or `\r\n`). This support includes the [JSON Lines (JSONL)](http://jsonlines.org/) format, where each line is a JSON object. 

Supported JSON structures include: 

#### Flat JSON

##### Simple key-value pairs.

```json
{ "id": 1, "temperature": 72 } 
```
#### Nested JSON 

##### Objects within objects.

```json
{ 
    "device": { "id": "sensor1", "location": "Seattle" }, 
    "reading": { "temp": 72, "humidity": 40 } 
} 
``` 

To work with nested fields, use the **Manage fields** transformation to select and rename fields, and the **Expand** transformation to flatten arrays. For more information, see [Process event data by using the event processing editor](./process-events-using-event-processor-editor.md).

In a schema-aware eventstream, Data preview expands nested objects up to five levels deep. For more information, see [Preview data in a schema-aware eventstream](./preview-data-schema-aware.md#explore-nested-json).

#### JSON Arrays 

##### Arrays of objects or values.

```json
[ 
    { "id": 1, "temperature": 72 }, 
    { "id": 2, "temperature": 68 } 
] 
``` 

#### JSON Lines (NDJSON) 

##### Each line is a valid JSON object.

```json
{"id":1,"temperature":72} 
{"id":2,"temperature":68} 
```

Eventstream can natively interpret all these JSON formats. You can transform these events and route them to any destination. 

Eventstream treats JSON property names as case-sensitive. Properties whose names differ only by letter case (for example, `Temp` and `temp`) or by leading or trailing whitespace are kept as separate fields.

### Avro 

Avro is a binary serialization format. Fabric Eventstream supports Avro event payloads in several forms: 
- Avro Object Container File (OCF) payloads, which are self-describing and include the writer schema in the file header.
    - The Avro schema is embedded in the OCF header (avro.schema).
    - Event records are encoded using standard Avro binary encoding, an [AVRO](https://avro.apache.org/docs/current/) format that supports [logical types](https://avro.apache.org/docs/++version++/specification/_print/).
    - Block-level compression is supported (null, deflate).
    - The reader implementation of the apacheavro format is based on the official [Apache Avro library](https://github.com/apache/avro).
- Binary Avro with Confluent Schema Registry: binary Avro payloads that reference schemas stored in Confluent Schema Registry.
    - Event payloads are encoded using standard Avro binary encoding.
    - Each event includes a schema identifier.
    - The schema is resolved at runtime from Confluent Schema Registry.
    - For setup and data preview details, see [Add Confluent Cloud for Apache Kafka source](./add-source-confluent-kafka.md).
- Binary Avro with Eventstream schema registry (upcoming).
- Other Avro formats (pass-through only) to custom endpoint.

> [!NOTE]
> In this article, we discuss event payload formats. The Fabric Schema Registry uses the Avro schema format to define event schemas. The schema format is different from the encoding of your event payloads, so your events don't need to be Avro-encoded to use a schema. For more information, see [Schema Registry in Fabric Real-Time Intelligence](../schema-sets/schema-registry-overview.md).

The following table summarizes the Avro format support across different destinations:

| Format | Support transformation | Direct ingestion for Eventhouse | Push Eventhouse, Lakehouse, and Activator | Custom endpoint |
|-------------------------------|------------------------|-------------------------------|---------------------------------------|-----------------|
| Avro OCF | Yes | Yes | Yes | Yes |
| Avro with schema in Confluent Schema Registry | Yes | Yes | Yes | Yes |
| Binary Avro with Eventstream schema registry (upcoming) | Upcoming | Upcoming | Upcoming | Upcoming |
| Other format of Avro | No | No | No | Yes |

### CSV 
A text file with comma-separated values (,). See [RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files](https://www.ietf.org/rfc/rfc4180.txt).

When you add an Azure Event Hubs or Azure IoT Hub source, select CSV as the data format. Then set the delimiter and specify whether the first row is a header.

#### With header: 

The first row contains column names. 

```
Id,name,temperature
1,Alice,72
2,Bob,68
```

#### Without header: 

No column names; data starts immediately. 

```
1,Alice,72 
2,Bob,68 
```

### Direct ingestion text formats (Eventhouse only) 

In addition to JSON, Eventstream can read event payloads in the following text file formats. Event Hubs and IoT Hub sources don't support these formats. Those sources support only JSON, CSV, and Avro. Use direct ingestion to route these events to Eventhouse. You can also consume these events directly from a custom endpoint. The Eventstream operator can't parse these events, and Eventstream can't send these events to Lakehouse or Activator.

The supported text formats for direct ingestion are: 

| Format | File extension | Description |
|--------|----------------|-------------|
| PSV | `.psv` | A text file with pipe-separated values (\|). |
| RAW | `.raw` | A text file whose entire contents is a single string value. |
| SCsv | `.scsv` | A text file with semicolon-separated values (;). |
| SOHsv | `.sohsv` | A text file with SOH-separated values. (SOH is ASCII codepoint 1; this format is used by Hive on HDInsight.) |
| TSV | `.tsv` | A text file with tab-separated values (\t). |
| TSVE | `.tsv` | A text file with tab-separated values (`\t`). A backslash character (`\`) is used for escaping. |
| TXT | `.txt` | A text file with lines delimited by \n. Empty lines are skipped. |

### Pass-through to custom endpoint (any format) 

Eventstream provides a flexible pass-through capability for any event format that doesn't fall into the above categories. In scenarios where the event payload is in an arbitrary or custom format, Eventstream connectors can still relay the data unmodified to a custom endpoint. 

- Supported sources: Any Eventstream source except Event Hubs or IoT Hub can utilize pass-through for unsupported formats.

- Destination: The data can only be sent to a custom endpoint when using pass-through.

- No transformation or additional destinations: The Eventstream operator doesn't parse or transform this data. So, pass-through events can't be ingested into Eventhouse nor sent to Lakehouse or Activator destinations.
