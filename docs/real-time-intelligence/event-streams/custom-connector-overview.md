---
title: Custom stream connector overview
description: Learn what the Fabric Eventstream custom stream connector is, when to use it, and how you build, upload, and use your own Kafka Connect source connector plugins in Fabric.
ms.topic: overview
ms.date: 12/21/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

# Custom stream connector overview

The custom stream connector lets you bring real-time data from any source into Microsoft Fabric, so that you can analyze, visualize, and act on every event your business depends on in one place. Whether the data comes from a proprietary system, a line-of-business application, a partner product, or an open-source project, you can stream it into Eventstream and use the full Real-Time Intelligence experience: process and route events, store them in an eventhouse or lakehouse, explore them in real-time dashboards, and trigger actions with Activator. You build or reuse a standard Apache Kafka Connect source connector and upload it to Fabric. Eventstream then runs it on the same managed connector runtime that powers its built-in connectors, so you don't wait for a new built-in connector or operate your own connector infrastructure.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

## Why use a custom stream connector

The custom stream connector extends Eventstream to any system that a Kafka Connect source connector can reach. It helps you:

- **Connect to more sources**: Stream data from proprietary systems, line-of-business applications, or niche services that don't have a built-in connector.
- **Reuse the Kafka Connect ecosystem**: Use a connector that you build with the standard Kafka Connect API, or reuse an existing open-source or partner connector.
- **Avoid managing infrastructure**: Eventstream runs the connector on a managed Kafka Connect cluster and handles offsets, monitoring, and topics for you.
- **Share connectors across your organization**: Each uploaded connector appears as a source tile in Real-Time hub, with a configuration experience that you design.

Common scenarios include:

- **Bring your existing connectors to Fabric**: If your organization already uses Kafka Connect connectors in its own systems, keep using them to stream data into Fabric when you adopt Fabric as your data platform.
- **Use open-source connectors**: Package a community connector for a source that Eventstream doesn't support yet.
- **Deliver connectors as an independent software vendor (ISV)**: Build a connector for your product or service so that your customers can stream its data into Fabric.

Before you build or upload a connector, check whether Eventstream already has a built-in connector for your system. For the list, see [Supported sources](add-manage-eventstream-sources.md#supported-sources).

## How it works

A connector author gets a Kafka Connect source connector by building one or reusing an open-source one. The author packages and tests the connector, uploads it to a custom stream connector item, and designs the settings that users see. Eventstream users then add the connector as a source in an eventstream, like a built-in connector, and Eventstream runs it on a managed Kafka Connect cluster.

:::image type="content" source="./media/custom-connector-overview/custom-stream-connector-flow.png" alt-text="Diagram that shows three stages: a connector author uploads a connector package to a custom stream connector item, the connector appears as a data source in Real-Time hub next to the built-in connector sources, and Eventstream runs a separate connector instance for each eventstream that uses it." lightbox="./media/custom-connector-overview/custom-stream-connector-flow.png":::

For the step-by-step flow, see [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md).

## Key concepts

- **Connector plugin**: A Kafka Connect source connector. Its classes extend the `SourceConnector` and `SourceTask` abstract classes. It connects to the external system, fetches data, and produces records.
- **Connector package**: A ZIP file that contains the connector JAR and all runtime dependencies. The JAR files can be at the root of the ZIP file or in folders. Each package contains exactly one source connector.
- **Custom stream connector item**: A Fabric item in your workspace that stores the connector's package versions, settings, name, icon, and description.
- **Data converter**: The component that serializes connector output before Eventstream receives it. Eventstream provides two built-in data converters, which you select with the **Data converter component** setting: **JSON** (`JsonConverter`) for structured output, and **None** (`ByteArrayConverter`) for raw bytes that pass through unchanged.
- **System variables**: Predefined variables that map values from the Eventstream connection and topic to connector properties, so you don't need to enter secrets directly.

## What Eventstream provides and what you provide

| Eventstream provides | You provide |
| --- | --- |
| A managed Kafka Connect runtime. | A Kafka Connect source connector plugin. |
| Built-in data converters: **JSON** (`JsonConverter`) and **None** (`ByteArrayConverter`). | A connector package that meets the packaging requirements. |
| Automatic offset tracking and resume after a restart. | Connector settings, defined in the plugin's `ConfigDef` and designed in the settings designer. |
| Connector health status, error reporting, and monitoring. | Connection details and credentials for the source system. |
| An eventstream topic (`${es_topic}`) for the connector's data. | Testing and maintenance of the connector code. |

Eventstream runs each customer's custom stream connectors in an isolated environment. After you add a custom stream connector to an eventstream, it works like a built-in connector. You get source status, metrics, and runtime logs, including logs for package validation, installation, and startup. Updating or deleting a package version doesn't affect connectors that already run in an eventstream.

## Permissions

Custom stream connector items use Fabric workspace roles to control who can manage a connector and who can use it:

| Workspace role | Permissions |
| --- | --- |
| Contributor or higher | Upload, update, and delete connector package versions. Add the connector to an eventstream from Real-Time hub, and select the package version to use. |
| Viewer | View the connector package. Add the connector to an eventstream from Real-Time hub. |
| No role | Can't see the connector in Real-Time hub or add it to an eventstream. |

To share a connector with colleagues in your organization, give them a role in the workspace that contains the custom stream connector item.

## Considerations

- Only Kafka Connect source connectors are supported. Sink connectors, single message transforms (SMTs), and custom data converters aren't supported. You upload only the connector plugin. You can't upload SMT or data converter packages.
- Each package must contain exactly one source connector class.
- Fabric doesn't host a connector development environment. Develop and test connectors on your own machine. The custom stream connector starter kit includes a local Docker environment that emulates the Eventstream runtime, so you can validate a connector before you upload it. For more information, see [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md#test-your-connector-locally).
- If you use a third-party connector, review its license and documentation. The third-party provider's terms and privacy statements govern your use of third-party connectors and data sources. Before you upload it, test the connector package with the starter kit to check that it loads, runs, and writes records to the eventstream topic. For more information, see [Test the connector locally](custom-connector-develop-deploy-starter-kit.md#test-the-connector-locally).

For the full list, see [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md).

## Get started

To try a custom stream connector without building one, use the USGS earthquake example. It streams live earthquake data from a public feed that doesn't need credentials. Its [releases](https://github.com/microsoft/fabric-event-streams/releases?q=usgs-earthquakes&expanded=true) include a connector package that you can upload in Fabric, and a deploy bundle that creates the item, connection, and eventstream with one PowerShell command. For details, see the [example's README](https://github.com/microsoft/fabric-event-streams/blob/main/Custom%20Stream%20Connector/examples/usgs-earthquakes/README.md).

Use these articles to build and use a custom stream connector:

| Article | Description |
| --- | --- |
| [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md) | Follow the end-to-end flow from getting a connector to running it, and learn what Eventstream does at runtime. |
| [Custom stream connector Kafka Connect architecture](custom-connector-kafka-connect-overview.md) | Understand connector plugins, data converters, and the data format at each pipeline stage. |
| [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md) | Follow best practices, avoid common mistakes, and review current limitations. |
| [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md) | Build your own connector or reuse an open-source one, then package, test, upload, and run it with the starter kit and an AI coding agent. |
| [Upload and manage a custom stream connector](custom-connector-upload-manage.md) | Upload the package, design the connector settings, and manage package versions. |
| [Add a custom stream connector to an eventstream](add-custom-stream-connector.md) | Add the connector to an eventstream as a source, and verify that it works. |

## Related content

- [Add and manage an eventstream source](add-manage-eventstream-sources.md#supported-sources)
- [Create and manage an eventstream](create-manage-an-eventstream.md)
- [Kafka Connect documentation](https://kafka.apache.org/documentation/#connect_overview)
