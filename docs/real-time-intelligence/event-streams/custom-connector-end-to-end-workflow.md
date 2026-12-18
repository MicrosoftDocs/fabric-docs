---
title: Custom stream connector end-to-end workflow
description: Learn the end-to-end workflow of a Fabric Eventstream custom stream connector, from getting and packaging a Kafka Connect source connector to uploading it, adding it to an eventstream, and releasing new versions.
ms.topic: concept-article
ms.date: 12/11/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

# Custom stream connector end-to-end workflow

By using an Eventstream custom stream connector, you can bring your own Kafka Connect source connector plugins into Microsoft Fabric. This article describes the end-to-end workflow, from getting a connector to running it in an eventstream, and what Eventstream does at runtime. Each step links to an article with the details.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

## Roles

Two roles work with a custom stream connector. One person can have both roles.

- **Connector author**: Builds or selects the connector, packages and tests it, uploads it to a custom stream connector item, and designs the settings that users see. The connector author needs Kafka Connect and Java knowledge.
- **Eventstream user**: Adds the connector as a source in an eventstream, provides the connection and settings, and monitors the source. The eventstream user doesn't need to know how the connector is built.

## End-to-end workflow

A custom stream connector goes through these steps, from development to production. Each step lists the role that performs it.

### Step 1: Get a connector

**Role**: Connector author

Build your own Kafka Connect source connector by using the custom stream connector starter kit, or reuse an existing open-source source connector. Decide the output format first, because it determines the **Data converter component** setting: **JSON** (`JsonConverter`) for structured values, or **None** (`ByteArrayConverter`) for raw bytes.

For details, see [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md).

### Step 2: Package the connector

**Role**: Connector author

Package the connector JAR and all its runtime dependencies as one ZIP file. The JAR files can be at the root of the ZIP file or in folders. Don't include Kafka Connect, Kafka clients, or SLF4J, which the Eventstream runtime provides. The package must contain exactly one source connector.

For details, see [Connector package requirements](custom-connector-develop-deploy-starter-kit.md#connector-package-requirements).

### Step 3: Test the connector locally

**Role**: Connector author

Fabric doesn't host a connector development environment. Test the connector on your own machine before you upload it. The starter kit includes a local Docker environment that emulates the Eventstream runtime.

For details, see [Test your connector locally](custom-connector-develop-deploy-starter-kit.md#test-your-connector-locally).

### Step 4: Upload the connector

**Role**: Connector author

Upload the ZIP file from Real-Time hub or from a custom stream connector item in your workspace. Fabric stores the package as a version of the custom stream connector item.

For details, see [Upload and manage a custom stream connector](custom-connector-upload-manage.md#upload-the-connector-package).

### Step 5: Design the connector settings

**Role**: Connector author

In the connector settings designer, select the **Data converter component**, specify whether the connector supports data preview, and design the user-facing settings that Eventstream prepopulates from the connector's `ConfigDef`.

For details, see [Design the connector settings](custom-connector-upload-manage.md#design-the-connector-settings).

### Step 6: Add the connector to an eventstream

**Role**: Eventstream user

The connector appears as a source tile in Real-Time hub. Add it to an eventstream, create or select a connection, and fill in the settings. Use system variables, such as `${password}` and `${es_topic}`, to map connection credentials and the eventstream topic to connector properties.

For details, see [Add a custom stream connector to an eventstream](add-custom-stream-connector.md).

### Step 7: Verify and monitor the connector

**Role**: Eventstream user

Publish the eventstream, preview the source data, and check the source status, metrics, and runtime logs.

For details, see [Verify the connector](add-custom-stream-connector.md#verify-the-connector).

### Step 8: Release new versions

**Role**: Connector author

Upload an updated package as a new version, and design its settings again. Existing sources keep running on their version. To move to a new version, add a new source that uses it.

For details, see [How package versions work](custom-connector-upload-manage.md#how-package-versions-work).

## What happens at runtime

When you publish an eventstream with a custom stream connector source, Eventstream:

- Deploys the connector on a managed Kafka Connect cluster. You don't manage the infrastructure.
- Replaces system variables in the connector properties with the values from the connection and the eventstream.
- Applies the data converter that you selected in **Data converter component** to every record.
- Writes the records to the eventstream topic (`${es_topic}`). Each eventstream offers one topic.
- Stores the connector's offsets, so that the connector resumes after a restart, a pause and resume, or a configuration update.
- Reports the source status, metrics, and runtime logs.

For more information about the runtime pipeline, see [Custom stream connector Kafka Connect architecture](custom-connector-kafka-connect-overview.md).

## Related content

- [Custom stream connector overview](custom-connector-overview.md)
- [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md)
- [Upload and manage a custom stream connector](custom-connector-upload-manage.md)
- [Add a custom stream connector to an eventstream](add-custom-stream-connector.md)
- [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md)
