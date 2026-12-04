---
title: Copy data to and from eventstreams using copy job (preview)
description: Learn how to use an eventstream as a destination or a source in Copy job to bridge batch and streaming data in Microsoft Fabric.
author: ukchrist
ms.author: ulrichchrist
ms.reviewer: tinglee
ms.topic: how-to
ms.date: 12/03/2026
ms.custom: copy-job, eventstreams
ai-usage: ai-assisted
---

# Copy data to and from Eventstreams using Copy job (Preview)

This article describes how to use Copy job with Eventstreams to bridge batch and streaming data in both directions:

- **Batch to stream**: Use an eventstream as a Copy job **destination** to publish new and changed data from Copy job sources that support incremental reads, such as Snowflake, Oracle, or SQL Server, as events. The eventstream can then route the events to Eventhouse, Activator, or other destinations for real-time analytics and event-driven apps.
- **Stream to batch**: Use an eventstream as a Copy job **source** to move streaming data to any Copy job destination, such as a lakehouse, a data warehouse, or an external database.

## Prerequisites

Before you begin, ensure you have the following:

**Fabric requirements:**

- A Fabric workspace with the necessary permissions to create a copy job and an eventstream.
- An eventstream in the workspace. To create one, see [Create an eventstream](../real-time-intelligence/event-streams/create-manage-an-eventstream.md).

**Source and destination requirements:**

- For batch to stream: a source data store supported by Copy job, and a connection to it. For example, a Lakehouse in OneLake that contains your source tables, or an external database such as Snowflake, SAP, Oracle, or SQL Server.
- For stream to batch: a destination data store supported by Copy job, and a connection to it.

For the full list of supported data stores, see [Connectors for Copy job](copy-job-connectors.md).

## Copy data to an eventstream (batch to stream)

Complete the following steps to create a copy job that publishes data from a source to an eventstream:

1. Select **+ New Item**, choose the **Copy job** icon, name your copy job, and select **Create**.

1. Choose the data store to copy data from. In this example, the source is a Lakehouse in OneLake: on the **OneLake catalog** tab, search for and select the Lakehouse, such as **RealtimeSalesOrders**.

    :::image type="content" source="media/copy-job-eventstream/choose-data-source.png" alt-text="Screenshot of the Choose data source step in the Copy job wizard, with a Lakehouse selected on the OneLake catalog tab." lightbox="media/copy-job-eventstream/choose-data-source.png":::

1. If you chose an external data store, enter your connection details and credentials to connect to the source. You can copy data securely within a VNET environment using an on-premises or VNET gateway. A Lakehouse in OneLake doesn't need a separate connection.

1. Select **Tables**, select the tables to copy, such as **dbo.RealtimeSalesOrders**, and check the data preview. Then select **Next**.

    :::image type="content" source="media/copy-job-eventstream/choose-data.png" alt-text="Screenshot of the Choose data step in the Copy job wizard, with a Lakehouse table selected and its data preview shown." lightbox="media/copy-job-eventstream/choose-data.png":::

1. Select your destination store. On the **OneLake catalog** tab, search for and select the **eventstream** that should receive the data, such as **es_SalesOrders**.

    :::image type="content" source="media/copy-job-eventstream/choose-data-destination.png" alt-text="Screenshot of the Choose data destination step in the Copy job wizard, with an eventstream selected on the OneLake catalog tab." lightbox="media/copy-job-eventstream/choose-data-destination.png":::

1. Review the column mapping. Each source row is sent to the eventstream as an event, and each mapped column becomes a field in the event.

1. On the **Settings** step, choose an incremental column for each table, such as a last-modified timestamp. An eventstream destination supports incremental copy only, and the write method is **Append**.

    :::image type="content" source="media/copy-job-eventstream/incremental-column.png" alt-text="Screenshot of the Settings step in the Copy job wizard, showing the Append write method and the incremental column selected for a source table." lightbox="media/copy-job-eventstream/incremental-column.png":::

    > [!NOTE]
    > Copy job initially runs a full load of each table and then sends only new or changed rows in subsequent runs.

1. Review the job summary, set the run option to **on schedule**, and select **Save + Run**.

    > [!NOTE]
    > Data reaches the eventstream each time the copy job runs, so end-to-end latency depends on the schedule. To react to source changes sooner, run the copy job more often or trigger it with Fabric Activator.

1. Open the eventstream. The copy job appears on the canvas as a source, between the source data store and the stream. Select the stream and use **Data preview** to confirm that events are arriving.

    :::image type="content" source="media/copy-job-eventstream/eventstream-data-preview.png" alt-text="Screenshot of the eventstream canvas with the copy job as a source, and the Data preview tab showing events from the Lakehouse table." lightbox="media/copy-job-eventstream/eventstream-data-preview.png":::

1. Add one or more destinations to the eventstream, such as an Eventhouse for real-time analytics or Activator for alerts, and select **Publish**.

## Copy data from an eventstream (stream to batch)

Complete the following steps to create a copy job that moves data from an eventstream to a destination:

1. Select **+ New Item**, choose the **Copy job** icon, name your copy job, and select **Create**.

1. Choose the data store to copy data from. On the **OneLake catalog** tab, search for and select the **eventstream** that contains your data, such as **es_SalesOrders**.

    :::image type="content" source="media/copy-job-eventstream/choose-eventstream-source.png" alt-text="Screenshot of the Choose data source step in the Copy job wizard, with an eventstream selected on the OneLake catalog tab." lightbox="media/copy-job-eventstream/choose-eventstream-source.png":::

1. Under **Select the streams**, select the stream to copy, such as **es_SalesOrders-stream**, and review the preview of the events. Then select **Next**.

    :::image type="content" source="media/copy-job-eventstream/choose-eventstream-data.png" alt-text="Screenshot of the Choose data step in the Copy job wizard, with an eventstream stream selected and a preview of its events shown." lightbox="media/copy-job-eventstream/choose-eventstream-data.png":::

1. Select your destination store.

1. On the **Settings** step, note that an eventstream source supports incremental copy only, so you can't choose between full and incremental copy. Each run copies only the events that arrived since the last successful run.

1. Choose an update method. Use **Append** to keep every event, or **Merge** with a key column to keep one row per key.

1. Review the job summary, set the run option to **on schedule**, and select **Save + Run**.

1. After the run completes, open the destination and confirm that the events were copied.

> [!NOTE]
> A record can be delivered more than once, for example when a run is retried. Include a unique key in your data so that you can deduplicate in the destination or use **Merge** as the update method.

## Next steps

- [What is Copy job in Data Factory](what-is-copy-job.md)
- [How to monitor a copy job](monitor-copy-job.md)
- [Change data capture (CDC) in copy job](cdc-copy-job.md)
- [Microsoft Fabric Eventstreams overview](../real-time-intelligence/event-streams/overview.md)
