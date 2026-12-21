---
title: Upload and manage a custom stream connector
description: Learn how to upload a Kafka Connect source connector package as a custom stream connector item in Fabric, design its connector settings, and manage package versions.
ms.topic: how-to
ms.date: 12/21/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

# Upload and manage a custom stream connector

A custom stream connector item stores your Kafka Connect source connector package in a Fabric workspace. This article shows connector authors how to upload a package, design the settings that users see when they add the connector to an eventstream, and manage package versions.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

## Prerequisites

- Access to a workspace assigned to a Fabric capacity or a trial capacity. Power BI Premium Per User (PPU) workspaces aren't supported.
- Contributor or higher permissions in the workspace.
- A connector package ZIP file that meets the [connector package requirements](custom-connector-develop-deploy-starter-kit.md#connector-package-requirements). Test the connector locally before you upload it. To try the steps without your own connector, download `usgs-earthquake-source-connector-<version>.zip` from the [USGS earthquake example releases](https://github.com/microsoft/fabric-event-streams/releases?q=usgs-earthquakes&expanded=true). When you design the settings for this package, set **Data converter component** to **JSON** and apply the other values in the example's [Fabric settings](https://github.com/microsoft/fabric-event-streams/tree/main/Custom%20Stream%20Connector/examples/usgs-earthquakes#fabric-settings).

## Upload the connector package

Upload the package from Real-Time hub, or create a custom stream connector item in a workspace first. Either way, Fabric stores the package as a version of a custom stream connector item.

### Upload from Real-Time hub

1. In Fabric, open **Real-Time hub**.
1. Select **Add data**.
1. Under **All data sources**, select the **Upload custom connector** tile.

   :::image type="content" source="./media/custom-connector-upload-manage/upload-custom-connector.png" alt-text="Screenshot of the Real-Time hub Add data page with the Upload custom connector tile highlighted under All data sources." lightbox="./media/custom-connector-upload-manage/upload-custom-connector.png":::

1. In the upload dialog, select the connector package and icon.
1. Enter the connector name and description.
1. Select the workspace where you want to create the custom stream connector item.
1. Select **Finish upload**.

   :::image type="content" source="./media/custom-connector-upload-manage/configure-custom-connector-upload.png" alt-text="Screenshot of the Upload custom connector dialog showing the package, workspace, item name, icon, and description fields." lightbox="./media/custom-connector-upload-manage/configure-custom-connector-upload.png":::

Fabric creates a custom stream connector item in the selected workspace. After the upload finishes, [design the connector settings](#design-the-connector-settings).

### Upload from a custom stream connector item

Use the **New item** entry point to create a custom stream connector item before you upload the package.

1. In a Fabric workspace, select **New item**.
1. In the **New item** pane, under **Get data**, select **Custom stream connector (preview)**.

   :::image type="content" source="./media/custom-connector-upload-manage/new-item-connector-details.png" alt-text="Screenshot of the New item pane with the Custom stream connector (preview) tile highlighted under Get data." lightbox="./media/custom-connector-upload-manage/new-item-connector-details.png":::

1. In the **New Custom stream connector** dialog, enter a **Name**, confirm the workspace under **Location**, and then select **Create**.

   :::image type="content" source="./media/custom-connector-upload-manage/new-item-custom-stream-connector.png" alt-text="Screenshot of the New Custom stream connector dialog showing the Name and Location fields and the Create button." lightbox="./media/custom-connector-upload-manage/new-item-custom-stream-connector.png":::

1. On the custom stream connector start page, select **Upload custom connector**.

   :::image type="content" source="./media/custom-connector-upload-manage/new-item-upload-package.png" alt-text="Screenshot of the custom stream connector start page with the Upload custom connector button highlighted." lightbox="./media/custom-connector-upload-manage/new-item-upload-package.png":::

1. Under **Connector package**, upload the ZIP file.
1. Optionally, upload an **Icon** and enter a **Description** for the connector.
1. Select **Finish upload**.

   :::image type="content" source="./media/custom-connector-upload-manage/new-item-finish-upload.png" alt-text="Screenshot of the custom connector upload page showing an uploaded ZIP package, optional Icon and Description fields, and the Finish upload button." lightbox="./media/custom-connector-upload-manage/new-item-finish-upload.png":::

The upload fails if the package doesn't contain exactly one concrete source connector class. Each custom stream connector item represents one connector, and can contain multiple package versions of it.

## Design the connector settings

After you upload the connector package, the connector settings designer opens. It has three panes:

- **System settings**: Define core connector behavior that you can configure only here. Users don't see these settings when they add the connector to an eventstream.
  - **Connector class**: The connector class that Eventstream discovered in the package. Eventstream fills it in automatically when users add the connector to an eventstream.
  - **Data converter component**: Select **JSON** (`JsonConverter`) for structured `Schema` and `Struct` output, or **None** (`ByteArrayConverter`) for raw `byte[]` pass-through. **None** is the default. This selection sets the value converter for the connector.
  - **Support data preview**: Select **Yes** only if reading from the source has no side effects. Select **No**, the default, for sources whose data can be consumed only once, such as queues. For how preview runs the connector, see [Data preview](custom-connector-design-guide-limitations.md#data-preview).
- **User-facing settings**: Define the runtime properties that users see when they configure the connector in an eventstream. Eventstream prepopulates this list from the connector's `ConfigDef`. Select **Add settings** to add a setting, drag settings to change their order, or delete settings that users don't need. For each setting, you can set:
  - **Group**: The section that the setting appears in, for example **Authentication**.
  - **Type**: The input control, for example **Single select**.
  - **Display name**: The label that users see.
  - **Key name**: The connector configuration key that the setting maps to.
  - **Dropdown options**, for a select type.
  - A default: **Default value** for an input type, such as a string, number, or password, or **Default option** for a select type. For example, set the default value of a topic or credential setting to a system variable such as `${es_topic}` or `${password}`.
  - A tooltip, by selecting **Include a tooltip**.
  - **Required**: Whether users must enter a value.

  Default values and default options only prefill the source form in the Fabric UI. Sources that you create with the REST API don't use them.

  To edit the settings definition as JSON instead, switch to the code view.
- **Preview**: Shows how the settings appear to users when they add the connector to an eventstream.

:::image type="content" source="./media/custom-connector-upload-manage/connector-settings-designer.png" alt-text="Screenshot that shows the connector settings designer with system settings, a required user-facing Eventstream topic setting whose default value is the es_topic system variable, and the preview pane." lightbox="./media/custom-connector-upload-manage/connector-settings-designer.png":::

Select **Save** to save the settings for the package version. For guidance on designing a good configuration experience, see [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md#configuration-and-ui).

After you save the settings, return to Real-Time hub and search for the connector name to find its source tile. On the tile, select **More options** (**...**) to perform one of these actions:

- **Connect**: Open the **Add data** wizard and add the source to an eventstream. For more information, see [Add a custom stream connector to an eventstream](add-custom-stream-connector.md).
- **Manage connector**: Open the custom stream connector item to manage its details and package versions.

## Manage the custom stream connector

Open the custom stream connector item from its workspace to manage the connector.

On the **Overview** page, you can:

- Select **New version package** to upload a new package version.
- Select **Edit overview** to change the connector name, description, or icon.
- Select **Connect** to add the default version to an eventstream.
- Select **Download** to download the connector package.

On the **Versions** page, you can:

- Select **Set as default version** to choose the version that Real-Time hub adds to an eventstream by default.
- Edit the connector settings of a version.
- Select **Delete** to remove a package version. Deleting a version prevents you from adding it to another eventstream but doesn't affect connectors that are already running.

:::image type="content" source="./media/custom-connector-upload-manage/manage-connector-versions.png" alt-text="Screenshot of the custom stream connector Versions page showing multiple package versions and the menu for connecting, downloading, editing settings, deleting, or setting the default version." lightbox="./media/custom-connector-upload-manage/manage-connector-versions.png":::

### How package versions work

- Each package version has its own connector settings. Settings don't carry over to a new version, so design them again after each upload.
- Uploading a new version doesn't change eventstreams that use an earlier version.
- An existing eventstream source can't switch to a new package version. To move to a new version, add a new source that uses it, check it, and then remove the old source. While both sources run, consumers receive duplicate records.
- A new source starts without saved offsets. If your connector must continue where the old source stopped, give it a start-position setting. Expect a small overlap, so make sure consumers can remove duplicates. For more information, see [Offsets and delivery guarantees](custom-connector-design-guide-limitations.md#offsets-and-delivery-guarantees).
- Increase the connector's version number for every release, so that the connector status shows which code is running.

## Limitations

- Changes to a connector's icon or description in the custom stream connector item don't appear in Real-Time hub.
- The custom stream connector item doesn't show which eventstreams use each package version. To see the version that a source uses, select the custom stream connector source in the eventstream, and check the version on the **Details** tab.

:::image type="content" source="./media/custom-connector-upload-manage/source-details-package-version.png" alt-text="Screenshot that shows the Details tab of a custom stream connector source in an eventstream, with the package version and the Open item link highlighted." lightbox="./media/custom-connector-upload-manage/source-details-package-version.png":::

For the full list of limitations, see [Known limitations and current support](custom-connector-design-guide-limitations.md#known-limitations-and-current-support).

## Related content

- [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md)
- [Develop and deploy a custom stream connector with the starter kit](custom-connector-develop-deploy-starter-kit.md)
- [Add a custom stream connector to an eventstream](add-custom-stream-connector.md)
- [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md)
