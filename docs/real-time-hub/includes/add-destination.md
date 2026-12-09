---
title: Add a destination to a data stream
description: Reusable instructions for choosing and configuring a destination in the Add data experience.
ms.topic: include
ms.date: 12/08/2026
ai-usage: ai-generated
---

<!-- Verified against Real-Time hub in Daily on 2026-12-08.
Reuse only in flows that expose the Destination step. Don't add this section to
source-only flows or replace guidance for entry points outside the V3 rollout.
Existing-item selection was checked without submitting Create data stream.
Author review: verify Create new table before documenting the new-table path. -->

## Add a destination (optional)

After you connect your data source, you can choose where to deliver the incoming events. You can also continue without a destination and add one later in the eventstream.

1. Select the **Destination** step.
1. Under **Choose a destination**, select an option that fits your scenario.

    :::image type="content" source="./media/add-destination/choose-destination.png" alt-text="Screenshot of the optional Destination step and its six destination choices." lightbox="./media/add-destination/choose-destination.png":::

    | Destination | Use it to |
    |---|---|
    | **Eventhouse** | Ingest events into KQL tables for real-time analysis and querying. |
    | **Custom endpoint** | Make events available to your own applications and services. |
    | **Notebook** | Process a stream with a Spark Structured Streaming job. |
    | **Lakehouse** | Transform and ingest events into Delta tables in OneLake. |
    | **Activator** | Monitor events and trigger actions when conditions are met. |
    | **No destination** | Continue without adding a destination. You can add one later in the eventstream. |

1. Follow the section for your selected destination.

> [!NOTE]
> These steps describe destination setup in the **Add data** experience, not configuration in the Eventstream editor. The settings available in each experience can differ. The screenshots use a sample data source, and some resource names are hidden. Complete the source configuration in your connector article first.

### Eventhouse

Choose an eventhouse to ingest events into a KQL database.

1. Select **Eventhouse**.
1. Under **Data preparation**, expand **Delivery settings** and choose how the destination receives events:
    - **Direct ingestion**: The destination reads events directly from its connected stream, instead of receiving events from a processing job.
    - **Process before delivery**: Eventstream processes the data before delivering it to the destination.

    :::image type="content" source="./media/add-destination/eventhouse-delivery-settings.png" alt-text="Screenshot of Eventhouse delivery settings with Direct ingestion and Process before delivery options." lightbox="./media/add-destination/eventhouse-delivery-settings.png":::

1. For **Eventhouse**, select the eventhouse that you want to send events to. To use **Choose from OneLake catalog**, find the eventhouse, select its row, and then select **Select**.
1. For **Database**, select the destination database.
1. If you selected **Process before delivery**, configure the additional settings:
    - For **Table**, select an existing table to receive the events.
    - For **Input data format**, select the format of the incoming events.
    - Under **When should this destination start receiving data?**, select **Start automatically** to start delivery after the eventstream is created, or **Start manually later** to configure and start the destination in Eventstream afterward.

    These additional settings aren't shown when you select **Direct ingestion**.

    :::image type="content" source="./media/add-destination/configure-eventhouse-destination.png" alt-text="Screenshot of the Eventhouse pane with database, input data format, and destination start settings." lightbox="./media/add-destination/configure-eventhouse-destination.png":::

After you create the eventstream, open it to configure advanced destination settings. Those settings are separate from this step.

### Custom endpoint

Choose a custom endpoint to make events available to your applications and services.

1. Select **Custom endpoint**.
1. Confirm that the **Destination** step shows **Selected**. No additional configuration is required in this step. The flow assigns the endpoint the name `Customendpoint`.

    :::image type="content" source="./media/add-destination/configure-custom-endpoint-destination.png" alt-text="Screenshot of Custom endpoint selected with a message that no configuration is needed in this step." lightbox="./media/add-destination/configure-custom-endpoint-destination.png":::

After you create the eventstream, open it to get the endpoint's connection details. You don't enter endpoint credentials or connection strings in this destination-selection step.

### Notebook

Choose an existing notebook to process a stream with Spark Structured Streaming.

1. Select **Notebook**. The **OneLake catalog** item picker appears.
1. Find the notebook that you want to use. Enter its name in **Filter by keyword**, or use **My data**, **All**, **Recent**, **Favorites**, or **Endorsed in your org** to narrow the list.
1. Select the notebook. The **Destination** step shows the selected notebook's name and a **Selected** status.

    :::image type="content" source="./media/add-destination/select-notebook-destination.png" alt-text="Screenshot of Notebook selected with the OneLake catalog filters for finding an existing notebook." lightbox="./media/add-destination/select-notebook-destination.png":::

This step selects an existing notebook. It doesn't ask you to enter Spark code or connection details.

### Lakehouse

Choose a lakehouse to ingest events into Delta tables in OneLake. Events reach the lakehouse through an Eventstream processing job, which can transform them before they're written.

1. Select **Lakehouse**.
1. For **Lakehouse**, select an existing lakehouse. To use **Choose from OneLake catalog**, find the lakehouse, select its row, and then select **Select**.
1. For **Delta table**, select an existing table to receive the events. This field appears after you select a lakehouse.
1. For **Input data format**, select the format of the incoming events.
1. Under **When should this destination start receiving data?**, choose one of the following options:
    - **Start automatically**: Publish the eventstream and start delivery after creation. Only new events are included.
    - **Start manually later**: Create the eventstream in a paused, unpublished state. You can configure tables and choose events in Eventstream before starting it.

    :::image type="content" source="./media/add-destination/configure-lakehouse-destination.png" alt-text="Screenshot of Lakehouse settings with the lakehouse, input data format, and automatic or manual start options." lightbox="./media/add-destination/configure-lakehouse-destination.png":::

### Activator

Choose an existing Activator item to monitor event data and trigger actions when conditions are met.

1. Select **Activator**. The **OneLake catalog** item picker appears.
1. Find the Activator item that you want to use. Enter its name in **Filter by keyword**, or use **My data**, **All**, **Recent**, **Favorites**, or **Endorsed in your org** to narrow the list.
1. Select the item. The **Destination** step shows the selected item's name and a **Selected** status.

    :::image type="content" source="./media/add-destination/select-activator-destination.png" alt-text="Screenshot of Activator selected with the OneLake catalog filters for finding an existing item." lightbox="./media/add-destination/select-activator-destination.png":::

This step selects an existing Activator item. It doesn't ask you to define a rule, condition, or action.

### No destination

Continue without a destination if you want to configure one later.

1. Select **No destination**.
1. Confirm that the page displays the message that you can create the stream without a destination and add one later in Eventstream.

When you finish configuring the destination, continue with the remaining steps in your connector article to create the data stream.