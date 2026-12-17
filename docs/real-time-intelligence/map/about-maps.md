---
title: About map items in Microsoft Fabric
description: Learn about map items in Fabric
ms.reviewer: smunk
author: sipa
ms.author: sipa
ms.date: 12/17/2026
ms.topic: article
ms.service: fabric
ms.subservice: rti-core
ms.search.form: Map item 
---

# What is a map in Fabric Maps?

Fabric Maps is a powerful geospatial visualization platform that transforms spatial data, whether static or real-time, into actionable intelligence. By uncovering patterns, relationships, and trends across space and time, maps reveal insights often missed in traditional charts and tables. Maps help you make informed decisions with greater clarity.

Map offers robust customization capabilities that you can use to tailor visualizations to your audience and data content. Overlay diverse data layers—such as bubbles, heatmaps, lines, polygons, and 3D extrusions—to represent complex spatial relationships. Each layer supports advanced styling options including color schemes, opacity, stroke width, interactive tooltips, and data labels. To enhance clarity and emphasize key insights, choose from multiple map styles like Grayscale, Road, Satellite, or Night.

For a high‑level overview of the Fabric Maps capability, see [What is Fabric Maps?](about-fabric-maps.md)

For instructions on how to create a map, see [Create a map](create-map.md).

## What is a map item?

A map is an interactive visualization canvas that lives in a Fabric workspace. Each map:

- Is stored as a Fabric item
- References one or more spatial data sources
- Renders data as layered geographic features on a basemap
- Supports both static and real‑time data

Unlike static images or exported visuals, map items remain connected to their underlying data and update automatically when the data changes.

## Data sources used by maps

Maps don't store data directly. Instead, they reference spatial data stored in other Fabric items, including:

- **Lakehouses** for historical or batch spatial data (such as GeoJSON files).
- **Eventhouses and KQL databases** for streaming or near‑real‑time data.
- **Ontology** for semantic map layers that bind spatial data to governed business entity types (such as customers, routes, or service areas). *(Deprecated on March 31, 2027—see [Recreate ontology layers from a lakehouse or an eventhouse](add-ontology-layer.md#recreate-ontology-layers-from-a-lakehouse-or-an-eventhouse).)*
- **External geospatial web services** for spatial data hosted outside Fabric. Use WFS, OGC API - Features, or Esri Feature Service for queryable vector features, and use WMS or WMTS for raster imagery.

- This separation allows you to govern, secure, and reuse your data independently of how it's visualized.

## Static and real‑time mapping

Fabric Maps supports both static and real‑time scenarios:

- **Static mapping** is commonly used for datasets that change infrequently, such as boundaries, infrastructure, or environmental features.
- **Real‑time mapping** is used to visualize live data streams, such as asset locations, events, or operational telemetry.

The same map can combine both types of data, enabling side‑by‑side analysis of historical context and live activity.

## Layers and visualization

Maps visualize data through layers. Each layer represents a dataset rendered in a geographic form, such as:

- Points
- Lines
- Polygons
- Heatmaps
- Extrusions

You can style layers independently to control appearance, interactivity, and visibility. By using this approach, you can overlay multiple datasets and explore how they relate spatially.

## Maps and tilesets

Maps and tilesets serve different purposes in Fabric Maps:

- A **map** is the visualization and interaction surface.
- A **tileset** is an optimized, preprocessed representation of large spatial datasets.

Use tilesets as data sources for maps when working with large or complex static datasets. For more information, see:

- [What is a tileset in Fabric Maps?](about-tile-sets.md)
- [Create a tileset](create-tile-sets.md)

## Map item permissions

Maps are Fabric items stored in a workspace and are governed by Fabric's permission model. Access to a map depends on workspace roles, map-level sharing, and permissions on the underlying data sources.

To understand how permissions work in Fabric Maps, see [Permissions in Fabric Maps](about-map-permissions.md).

## When to use a map

Use a map when you need to:

- Explore data by geographic location
- Monitor live spatial activity
- Combine historical and real‑time spatial data
- Share interactive geographic insights with others

Maps are particularly well suited for operational intelligence, routing, asset tracking, and location‑based analytics scenarios.

## Next steps

To learn how to create and configure a map:

> [!div class="nextstepaction"]
> [Create a map](create-map.md)

To configure map-wide appearance and behavior:

> [!div class="nextstepaction"]
> [Configure map settings](configure-map-settings.md)

To configure how individual layers are displayed:

> [!div class="nextstepaction"]
> [Configure layer settings](customize-map.md)

To understand the broader Fabric Maps capability:

> [!div class="nextstepaction"]
> [What is Fabric Maps?](about-fabric-maps.md)

For a tutorial demonstrating an end-to-end mapping scenario:

> [!div class="nextstepaction"]
> [Tutorial: Build real-time work order routing with Fabric Maps](tutorial-real-time-work-order-routing-application.md)
