---
title: Schema-aware eventstreams overview (preview)
description: Learn how schema-aware eventstreams process schematized, classified, and untyped events and provide enhanced data preview in Microsoft Fabric.
ms.reviewer: arindamc
ms.topic: concept-article
ms.date: 12/06/2026
ms.custom: schema-aware-eventstream, preview
ms.search.form: Schema-aware eventstreams
ai-usage: ai-assisted
---

# Schema-aware eventstreams in Microsoft Fabric (preview)

Streaming solutions often process events with different, evolving, or drifting schemas
and multiple event types. Schema-aware eventstreams let you ingest, explore, and process
these events in one pipeline, whether they are tagged with registered schemas or arrive
as unschematized payloads.

A key addition in schema-aware eventstreams is the
[enhanced data preview](./preview-data-schema-aware.md). Use it to explore event payloads
and event types before configuring processing logic.

> [!IMPORTANT]
> Schema-aware eventstreams are in **preview**. You opt in when you create a new
> eventstream; you can't enable the schema-aware experience on an existing eventstream.
> Existing eventstreams continue to work as before. Preview capabilities are subject to
> change before general availability.

## Choose an eventstream experience

When you create a new eventstream, choose the experience that fits your requirements:

- **Existing eventstream experience.** Use this experience when you don't need the
  schema-aware features described in this article. For the create flow, see
  [Create an eventstream in Microsoft Fabric](./create-manage-an-eventstream.md).
- **Schema-aware eventstream (preview).** Choose this experience to explore nested
  payloads and headers, distinguish unschematized event shapes, or process schematized,
  classified, and untyped events together. To opt in, see
  [Create a schema-aware eventstream (preview)](./create-schema-aware-eventstream.md).

For multiple schema inferencing in the existing experience, see
[Enhance event processing by using multiple schema inferencing](./process-events-with-multiple-schemas.md).

## Understand the event types

A schema-aware eventstream can contain these three event categories in the same pipeline:

| Event category | Description |
| --- | --- |
| Schematized | Events associated with schemas registered in an event schema set. |
| Classified | Unschematized events grouped into event types by a classifier or discriminator field, such as `deviceType`. |
| Untyped | Unschematized events that haven't been assigned a classified event type. |

Classification distinguishes event types; it doesn't register schemas in an event schema
set. For source-association and validation requirements, see
[Use schemas in eventstreams](../schema-sets/use-event-schemas.md).

## Key capabilities

Use the following capabilities to explore and process mixed event types.

### Explore streaming data with enhanced data preview

The enhanced data preview experience helps you inspect and understand streaming data
before you build processing logic. You can:

- Explore deeply nested event payloads.
- View event headers and metadata.
- Download selected events as JSON for further analysis.

For more information, see
[Preview data in a schema-aware eventstream (preview)](./preview-data-schema-aware.md).

### Classify unschematized events with different shapes

A single stream can contain unschematized events with different shapes. The classifier
workflow lets you select a classifier or discriminator field, such as `deviceType`.
The eventstream uses that field to distinguish and organize event types while keeping
them in one pipeline.

For more information, see
[Classify unschematized events (preview)](./process-events-with-classifier.md).

### Process events with schemas registered in a Schemaset

Schema-aware eventstreams integrate with generally available event schema sets and the
Fabric tenant-level schema registry. Events tagged with registered schemas can be
automatically recognized and processed by using their corresponding schema definitions.
This integration helps you govern, discover, and reuse data contracts across your
organization.

Schematized events use the CloudEvents format. The `ce-type` header identifies
the registered event type so the eventstream can apply the corresponding schema.

For more information, see
[Use schemas in eventstreams](../schema-sets/use-event-schemas.md).

### Process mixed event types in one eventstream

Schematized, classified, and untyped events can coexist in one eventstream without
requiring a separate pipeline for each event type.

When you configure a no-code operator or a
[destination that supports schema selection](../schema-sets/use-event-schemas.md#supported-destinations),
use the **Input schema** list to choose a schematized event, a classified event, or the
untyped input. The selection determines the event shape available to that operator or
destination.

In this example, classified types appear under **Dynamic events**. The untyped input is
labeled **Untyped events** in the field and **Unschematized events** in the open list.

:::image type="content" source="./media/schema-aware-eventstreams-overview/select-input-schema.png" alt-text="Screenshot of a Filter operator's Input schema list showing Unschematized events and Dynamic events groups." lightbox="./media/schema-aware-eventstreams-overview/select-input-schema.png":::

Use this capability when sources have different levels of schema maturity or when you
want to adopt registered schemas incrementally.

## Get started

1. [Create a schema-aware eventstream (preview)](./create-schema-aware-eventstream.md)
1. [Add and configure a source](./add-manage-eventstream-sources.md). If you use registered
   schemas, follow the schema-association procedure for your
   [supported source](../schema-sets/use-event-schemas.md#supported-sources).
   Then begin ingesting events.
1. [Preview data in a schema-aware eventstream (preview)](./preview-data-schema-aware.md).
1. If your unschematized events have different shapes,
   [classify the events](./process-events-with-classifier.md).

For an end-to-end example, see
[Tutorial: Explore and classify events with different schemas](./tutorial-explore-classify-schema-aware-events.md).
