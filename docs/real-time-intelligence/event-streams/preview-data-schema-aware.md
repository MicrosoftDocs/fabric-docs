---
title: Preview data in a schema-aware eventstream (preview)
description: Learn how to inspect rows, headers, metadata, and nested JSON and download selected events in a schema-aware Eventstream.
ms.reviewer: arindamc
ms.topic: how-to
ms.date: 12/12/2026
ms.custom: schema-aware-eventstream, preview
ms.search.form: Schema-aware Eventstream data preview
ai-usage: ai-assisted
---

# Preview data in a schema-aware eventstream (preview)

The enhanced data preview in a schema-aware eventstream helps you inspect
event payloads, headers, metadata, and nested JSON before you configure
processing logic. You can also explore schematized, classified, and untyped
events and download selected rows as JSON.

> [!IMPORTANT]
> Schema-aware eventstreams are in **preview**. For the existing data-preview
> experience, see
> [Preview data in an eventstream](./preview-data.md).

## Prerequisites

- A schema-aware eventstream. See
  [Create a schema-aware eventstream (preview)](./create-schema-aware-eventstream.md).
- Contributor or higher permissions on the workspace that contains the
  eventstream.
- A source that is sending events to the eventstream.

## Open data preview

1. Open the schema-aware eventstream.
1. Select the source, stream, operator, or destination that you want to inspect.
1. On the lower pane, select **Data preview**.

The preview displays up to 200 events.

Use the preview toolbar to select a time range: **1h**, **6h**, **12h**, or **Custom**.
Select the refresh icon to refresh the preview. The **Last refreshed** value appears
below the **Event type** pane.

To see more rows at once, select the expand icon to the right of **View row details**.
Data preview opens in a larger dialog, giving you more space to explore the grid.

## View row details

1. In **Data preview**, select the checkbox for a row.
1. On the preview toolbar, select **View row details**.

   :::image type="content" source="./media/preview-data-schema-aware/open-row-details.png" alt-text="Screenshot of a selected event row and the View row details button in Data preview." lightbox="./media/preview-data-schema-aware/open-row-details.png":::

   The **Row details** dialog opens with separate **Header** and **Payload** tabs.

1. Select **Payload** to inspect the complete event payload.

   :::image type="content" source="./media/preview-data-schema-aware/view-row-details.png" alt-text="Screenshot of the Row details dialog with the Payload tab showing a nested JSON event." lightbox="./media/preview-data-schema-aware/view-row-details.png":::

1. Select **Header** to inspect the available event headers and metadata.

   The fields on the **Header** tab can vary by event source and the metadata
   available for that event.

## Explore nested JSON

1. Find a preview column that contains a nested JSON object.
1. On the nested column header, select **Expand objects**. The screenshots use
   a column named `payload`.

   :::image type="content" source="./media/preview-data-schema-aware/expand-nested-json-click-header.png" alt-text="Screenshot of the Expand objects option on a nested payload column in Data preview." lightbox="./media/preview-data-schema-aware/expand-nested-json-click-header.png":::

   Each selection expands one level of the object into new grid columns. Data
   preview supports a maximum nested depth of five levels.

   :::image type="content" source="./media/preview-data-schema-aware/expanded-nested-json-columns-with-level-1-breadcrumb.png" alt-text="Screenshot of expanded JSON fields displayed as grid columns with the L1 payload breadcrumb." lightbox="./media/preview-data-schema-aware/expanded-nested-json-columns-with-level-1-breadcrumb.png":::

1. Continue expanding to inspect deeper levels.

   A breadcrumb above the grid shows the current level, starting at **L0 Events**.
   For example, expanding `payload` adds **L1 payload**.

1. To collapse the view or return to a previous level, select an earlier level
   in the breadcrumb. Select **L0 Events** to return to the top-level event grid.

## Download selected events

1. In **Data preview**, select the checkboxes for the rows that you want to export.
1. On the preview toolbar, select **Download**.

You download only the selected rows. The download uses JSON format.

:::image type="content" source="./media/preview-data-schema-aware/download-selected-rows.png" alt-text="Screenshot of multiple selected event rows and the Download button in Data preview." lightbox="./media/preview-data-schema-aware/download-selected-rows.png":::

## Explore different event types

A schema-aware eventstream can contain schematized, classified, and untyped events.
The **Event type** pane on the left side of **Data preview** lists the event types
present in your data:

- Schematized events are associated with registered schemas.
- Classified events are grouped by a classifier or discriminator field.
- Untyped events don't have an assigned registered schema or classified event type.

The screenshots in this article show **Untyped events**. Schematized and classified
events also appear in this pane when present.

For an example showing classified events in the left pane, see
[Classify events](./process-events-with-classifier.md#classify-events).

Use the pane to filter the rows displayed in the preview:

1. Expand an event category to see its event types.
1. Select the checkboxes for the event types that you want to display. Clear the
   checkboxes for the types that you want to hide.
1. To inspect one event type, leave only that type selected.

The grid shows only events that match your selections. This filters the preview;
it doesn't add a filter operation to your eventstream.

For unschematized events with different shapes,
[identify and save a classifier](./process-events-with-classifier.md#classify-events).
Then use **Classified events** in the **Event type** pane to inspect the detected types.

## Limits

| Capability | Limit |
| --- | --- |
| Events shown in data preview | Up to 200 events |
| Nested JSON depth | Up to five levels |
| Download format | JSON |
| Download scope | Selected rows only |

## Related content

- [Schema-aware eventstreams overview (preview)](./schema-aware-eventstreams-overview.md)
- [Create a schema-aware eventstream (preview)](./create-schema-aware-eventstream.md)
- [Classify unschematized events (preview)](./process-events-with-classifier.md)
- [Monitor the status and performance of an eventstream](./monitor.md)
