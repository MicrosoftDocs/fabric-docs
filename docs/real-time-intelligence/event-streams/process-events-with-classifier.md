---
title: Classify unschematized events in a schema-aware eventstream (preview)
description: Learn how to use the classifier workflow to organize unschematized events with different shapes in one schema-aware eventstream.
ms.reviewer: arindamc
ms.topic: how-to
ms.date: 12/12/2026
ms.custom: schema-aware-eventstream, preview
ms.search.form: Classifier workflow eventstream
ai-usage: ai-assisted
---

# Classify unschematized events in a schema-aware eventstream (preview)

Some streams contain unschematized events with different shapes. For example, an
IoT stream might contain events from multiple device types. In a schema-aware
eventstream, use the classifier workflow to identify a classifier or
discriminator field, such as `deviceType`, by selecting it as the classifier
column. The eventstream uses the field to distinguish and organize event types while
keeping them in one pipeline.

Classification doesn't register schemas in an event schema set.

> [!IMPORTANT]
> The classifier workflow is part of **schema-aware eventstreams**, which are in
> preview. For multiple-schema inferencing in the existing eventstream
> experience, see
> [Enhance event processing by using multiple schema inferencing](./process-events-with-multiple-schemas.md).

## When to use the classifier workflow

Use the workflow when:

- Events are unschematized.
- Multiple event types or shapes flow through the same stream.
- Events contain a field whose value identifies the event type, such as
  `deviceType`, `eventType`, or `entityType`.
- You want to process the event types in one pipeline instead of creating
  separate eventstreams.

## Prerequisites

- A schema-aware eventstream (preview). See
  [Create a schema-aware eventstream (preview)](./create-schema-aware-eventstream.md).
- Contributor or higher permissions on the workspace that contains the
  eventstream.
- A configured source sending unschematized events. Verify that events appear in
  [enhanced data preview](./preview-data-schema-aware.md) before you choose a classifier.

## Choose a classifier column

Choose a classifier or discriminator field that:

- Is present on the events that you want to classify.
- Has a stable value for each event type.
- Has a limited set of meaningful values. Avoid high-cardinality fields, such as
  unique identifiers, which can create too many event types and make the
  eventstream difficult to manage.

For example, consider an IoT stream that contains these events:

```json
{ "deviceType": "thermostat", "deviceId": "T-01", "temperature": 21.8 }
{ "deviceType": "occupancy_sensor", "deviceId": "OCC-01", "occupied": true }
```

The `deviceType` field distinguishes thermostat events from occupancy-sensor events.
The screenshots use a larger building-device sample with four event types.

## Classify events

1. Open your schema-aware eventstream in **Edit** mode.
1. Select the stream that contains the unschematized events.
1. Select **Data preview**. On the preview toolbar, select
   **Classify unschematized events**.

   The **Classify unschematized events** dialog opens.

   :::image type="content" source="./media/process-events-with-classifier/manage-classifier.png" alt-text="Screenshot of the Data preview grid with the Classify unschematized events button." lightbox="./media/process-events-with-classifier/manage-classifier.png":::

1. Select the classifier column that identifies each event type, such as
   `deviceType`.

   You can select a nested field as the classifier column.

1. Review the event types identified from the field values.
1. Select **Save**.

   :::image type="content" source="./media/process-events-with-classifier/configure-classifier.png" alt-text="Screenshot of the Classify unschematized events dialog with deviceType selected, four detected event types, and the Save button." lightbox="./media/process-events-with-classifier/configure-classifier.png":::

1. After you save, expand **Classified events** in the **Event type** pane of
   **Data preview** in **Edit** mode. To inspect one event type's detected shape,
   leave only that type's checkbox selected and clear the others.

   :::image type="content" source="./media/process-events-with-classifier/classified-event-types.png" alt-text="Screenshot of Data preview with four classified event types listed in the Event type pane." lightbox="./media/process-events-with-classifier/classified-event-types.png":::

1. Select **Publish** to apply your eventstream changes. Saving the classifier
   doesn't publish the eventstream.

   After publishing, open the stream's **Data preview** in **Live** view and confirm
   the classified event types and fields.

## Classifier behavior

- If the classifier column is missing or its value is null, the event remains
  untyped and continues through the eventstream.
- When a new classifier value arrives, the eventstream automatically adds a new
  classified event type.

## Explore and process classified events

Use enhanced data preview to inspect the payload, headers, and metadata
for each classified event type. You can also download selected events as JSON.
For more information, see
[Preview data in a schema-aware eventstream (preview)](./preview-data-schema-aware.md).

When you configure a no-code operator or a
[destination that supports schema selection](../schema-sets/use-event-schemas.md#supported-destinations),
use **Input schema** to choose a classified event type. This choice determines the event
shape available to that operator or destination.
For the selection experience, see
[Process mixed event types in one eventstream](./schema-aware-eventstreams-overview.md#process-mixed-event-types-in-one-eventstream).

For SQL processing, see
[Generate and reuse common table expressions](./process-events-using-sql-code-editor.md#generate-and-reuse-common-table-expressions).

For a complete sample, see
[Tutorial: Explore and classify events with different schemas](./tutorial-explore-classify-schema-aware-events.md).

## Related content

- [Schema-aware eventstreams overview (preview)](./schema-aware-eventstreams-overview.md)
- [Create a schema-aware eventstream (preview)](./create-schema-aware-eventstream.md)
- [Preview data in a schema-aware eventstream (preview)](./preview-data-schema-aware.md)
- [Use schemas in eventstreams](../schema-sets/use-event-schemas.md)
