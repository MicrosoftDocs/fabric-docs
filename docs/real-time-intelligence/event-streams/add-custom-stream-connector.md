---
title: Add a custom stream connector to an eventstream
description: Learn how to add a custom stream connector as a source to an eventstream, configure its connection and settings, and verify that it works.
ms.topic: how-to
ms.date: 12/21/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
ai-usage: ai-assisted
---

# Add a custom stream connector to an eventstream

Microsoft Fabric provides built-in connectors for many real-time data sources. If a built-in connector isn't available for your source, use a custom stream connector to upload a Kafka Connect source connector plugin. The connector then appears as a source in Real-Time hub, where you can configure it and add it to an eventstream.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

This article shows you how to add an uploaded custom stream connector to an eventstream as a source and verify that it works. If you're new to the custom stream connector, start with [Custom stream connector overview](custom-connector-overview.md). To build, package, and upload a connector, follow the [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md).

## Prerequisites

Before you begin, ensure you have:

- Access to a workspace assigned to a Fabric capacity or a trial capacity.
- Contributor or higher permissions in the workspace.
- A custom stream connector that's uploaded to a workspace, with its connector settings designed. For more information, see [Upload and manage a custom stream connector](custom-connector-upload-manage.md).
- The connection details and settings values for your source.

## Create an eventstream with a custom stream connector

After you upload the custom stream connector and design its settings, use it as an eventstream source to ingest data into Fabric. Follow these steps to create a new eventstream from Real-Time hub.

1. In Real-Time hub, select **Add data**. Under **All data sources**, select **Custom**, and then select your custom stream connector's tile.

   :::image type="content" source="./media/add-custom-stream-connector/select-custom-connector-connect.png" alt-text="Screenshot of the Add data page in Real-Time hub with the Custom filter selected and the USGS Earthquakes custom stream connector tile highlighted." lightbox="./media/add-custom-stream-connector/select-custom-connector-connect.png":::

1. On the **Source configuration** step of the **Add data** wizard, create or select a connection to the source. The custom stream connector supports username and password authentication or API key authentication. Connections don't have an anonymous option. If the source doesn't need authentication, use username and password authentication with placeholder values, and don't map `${username}` or `${password}` to connector settings. If the source is in a virtual network or an on-premises network, select a streaming virtual network data gateway for the connection. For more information, see [Create and manage streaming virtual network data gateway](create-manage-streaming-virtual-network-data-gateways.md).
1. If you have Contributor or higher permissions for the connector's workspace, select the package version under **Connect to version**. This setting isn't available with Viewer permissions.
1. Under **ClassName**, check the fully qualified Kafka connector class name, for example `com.example.plugin.connector.MySourceConnector`. Eventstream fills it in automatically from the package.
1. Enter values for the connector settings, select **Connect**, and then complete the wizard. The fields follow the user-facing settings that the connector author designed in the connector settings designer. For more information, see [Design the connector settings](custom-connector-upload-manage.md#design-the-connector-settings).

:::image type="content" source="./media/add-custom-stream-connector/configure-connection-settings.png" alt-text="Screenshot of the Source configuration step of the Add data wizard showing the connection, system variables, package version, class name, USGS Earthquakes connector settings, and optional configurations." lightbox="./media/add-custom-stream-connector/configure-connection-settings.png":::

You can use these system variables as connector property values:

| System variable | Value |
| --- | --- |
| `${username}` | Username stored in the selected connection. For OAuth with client credentials, this variable also represents the client ID. |
| `${password}` | Password stored in the selected connection. For OAuth with client credentials, this variable also represents the client secret. |
| `${server}` | Server address stored in the selected connection. |
| `${key}` | API key stored in the selected connection. |
| `${es_topic}` | The eventstream topic, the default topic that Eventstream provides to receive source data. |

For example, set a connector's `connection.password` property to `${password}`. Use system variables for credentials instead of entering secrets directly in connector properties.

Eventstream resolves the system variables with these rules:

- `${server}`, `${username}`, `${password}`, and `${key}` are replaced only when they're the entire value. For example, `Bearer ${key}` is passed to the connector as is.
- `${es_topic}` is replaced anywhere in a key or a value.
- Settings with an empty key or value, or with a variable that resolves to an empty value, are dropped.
- The connection always needs a server, even if the connector doesn't use `${server}`.

### Optional service settings

Add these settings in **Optional configurations** to override the Eventstream defaults:

| Key | Default | Description |
| --- | --- | --- |
| `tasks.max` | `1` | The number of tasks. All tasks run on the same worker. |
| `value.converter.schemas.enable` | `true` | With the **JSON** data converter, set to `false` to send only the payload, without the schema envelope. |
| `value.converter.decimal.format` | `BASE64` | With the **JSON** data converter, set to `NUMERIC` to send decimals as JSON numbers. |

Don't add `transforms` keys or set `value.converter` to a custom converter class. The custom stream connector doesn't support SMTs or custom data converters, and a `transforms` key makes the source fail. The one exception is `value.converter` = `org.apache.kafka.connect.json.JsonConverter`, for a source that you create with the REST API when the package's **Data converter component** is still **None**. For details, see [Deploy with the REST API](custom-connector-develop-deploy-starter-kit.md#deploy-with-the-rest-api).

### Start from the custom stream connector item or an eventstream

You can also start this setup from the custom stream connector item. Select **Connect** on the ribbon or on a package version's menu, and then complete the **Add data** wizard.

:::image type="content" source="./media/add-custom-stream-connector/connect-custom-connector.png" alt-text="Screenshot of the USGS Earthquakes custom stream connector item with Connect highlighted on the ribbon." lightbox="./media/add-custom-stream-connector/connect-custom-connector.png":::

To add a custom stream connector to an existing eventstream, start from the eventstream editor:

1. In the edit mode, select **Add source** > **Connect data sources** on the ribbon.

   :::image type="content" source="./media/add-custom-stream-connector/add-source-menu.png" alt-text="Screenshot of the eventstream editor with the Add source menu open and Connect data sources highlighted." lightbox="./media/add-custom-stream-connector/add-source-menu.png":::

1. In the **Add data** wizard, under **All data sources**, select **Custom**, and then select your custom stream connector's tile.

   :::image type="content" source="./media/add-custom-stream-connector/select-custom-connector-from-all-sources.png" alt-text="Screenshot of the Add data wizard opened from the eventstream editor with the Custom filter selected and the USGS Earthquakes custom stream connector tile highlighted." lightbox="./media/add-custom-stream-connector/select-custom-connector-from-all-sources.png":::

1. Complete the **Add data** wizard to configure the connector and add the source to your eventstream.

## Verify the connector

After you add the source, open the eventstream and confirm that the custom stream connector appears on the canvas. Publish the eventstream to deploy the connector.

Use one of these methods to verify that the connector works:

- Preview the source data in the eventstream. The source preview shows each record value as JSON without a schema envelope, whatever data converter the connector uses. To see the events as they arrive in the stream, preview the stream node.
- Check the source state and metrics.
- Open the source's runtime logs and check for connection, configuration, or processing errors.

:::image type="content" source="./media/add-custom-stream-connector/preview-custom-connector-data.png" alt-text="Screenshot of an eventstream with an active USGS Earthquakes custom stream connector source and earthquake records in the Data preview pane." lightbox="./media/add-custom-stream-connector/preview-custom-connector-data.png":::

## Limitations

- An existing source can't switch to a new package version. To use a new version, add a new source. For more information, see [How package versions work](custom-connector-upload-manage.md#how-package-versions-work).

For the full list of limitations, see [Known limitations and current support](custom-connector-design-guide-limitations.md#known-limitations-and-current-support).

## Related content

- [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md)
- [Upload and manage a custom stream connector](custom-connector-upload-manage.md)
- [Add and manage an eventstream source](add-manage-eventstream-sources.md)
- [Create and manage an eventstream](create-manage-an-eventstream.md)
- [Preview data in an eventstream](preview-data.md)
- [Monitor eventstreams](monitor.md)
- [Add an Apache Kafka source to an eventstream](add-source-apache-kafka.md)
