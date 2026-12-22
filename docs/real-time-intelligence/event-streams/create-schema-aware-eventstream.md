---
title: Create a schema-aware eventstream (preview)
description: Learn how to create a schema-aware eventstream in Microsoft Fabric and get started with enhanced data preview.
ms.reviewer: arindamc
ms.topic: how-to
ms.date: 12/06/2026
ms.custom: schema-aware-eventstream, preview
ms.search.form: Create schema-aware eventstream
ai-usage: ai-assisted
---

# Create a schema-aware eventstream in Microsoft Fabric (preview)

This article shows you how to opt in to the schema-aware experience when you create a
new eventstream. Schema-aware eventstreams let you process events with or without
registered schemas and explore them with enhanced data preview. For
capabilities and event types, see the
[schema-aware eventstreams overview](./schema-aware-eventstreams-overview.md).

> [!IMPORTANT]
> Schema-aware eventstreams are in preview. You can't enable the schema-aware
> experience on an existing eventstream. Create a new eventstream and opt in during
> creation. The existing experience remains available, and existing eventstreams
> aren't changed.

## Prerequisites

You need access to a workspace with the Fabric capacity or Fabric Trial workspace type
and Contributor or higher permissions.

You don't need an event schema set to create the eventstream. Registered schemas are
managed in generally available
[event schema sets](../schema-sets/schema-registry-overview.md#schema-sets).

## Create a schema-aware eventstream

1. In the Fabric portal, select the workspace where you want the eventstream.
1. On the workspace page, select **+ New item** on the command bar.
1. On the **New item** page, search for and select **Eventstream**.
1. In the **New Eventstream** dialog, enter a name.
1. Select **Enable schema-aware eventstream (Preview)** to opt in.

    :::image type="content" source="./media/create-schema-aware-eventstream/enable-schema-aware-eventstream.png" alt-text="Screenshot of the New Eventstream dialog with Enable schema-aware eventstream selected." lightbox="./media/create-schema-aware-eventstream/enable-schema-aware-eventstream.png":::

1. Select **Create**.

    Creating the eventstream can take a few seconds. When it's ready, the
    eventstream editor will open automatically.

## Next steps

1. If the schemas of your events are registered in a Schemaset, follow the schema-association procedure to
   [add and configure a supported source](../schema-sets/use-event-schemas.md#supported-sources).
   Otherwise, [add and configure a source](./add-manage-eventstream-sources.md).
   Then begin ingesting events.
1. Use [enhanced data preview](./preview-data-schema-aware.md) to explore nested
   payloads, event headers, and metadata, and download selected events as JSON.

    The following example shows a selected event row in **Data preview** with
    **View row details** highlighted.

    :::image type="content" source="./media/preview-data-schema-aware/open-row-details.png" alt-text="Screenshot of a selected event row in Data preview with View row details highlighted." lightbox="./media/preview-data-schema-aware/open-row-details.png":::

1. If your unschematized events have different shapes,
   [classify the events](./process-events-with-classifier.md).

For an end-to-end example, see
[Tutorial: Explore and classify events with different schemas](./tutorial-explore-classify-schema-aware-events.md).
