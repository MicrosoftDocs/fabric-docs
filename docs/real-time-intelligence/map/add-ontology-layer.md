---
title: Create a map layer from ontology entities in Fabric Maps
description: Learn how to create a map layer from ontology entities in Fabric Maps.
ms.reviewer: smunk
author: deniseatmicrosoft
ms.author: limingchen
ms.topic: article
ms.service: fabric
ms.subservice: rti-core
ms.date: 12/17/2026
ms.search.form: Data filtering
---

# Create a map layer from ontology entities in Fabric Maps

This article shows how to create a new map layer in Fabric Maps by connecting to an ontology and visualizing ontology entities using spatial properties such as latitude and longitude.

Fabric Maps can connect directly to ontology items in your workspace and render entity instances as spatial features on a map. This allows you to visualize real-world business concepts—such as facilities, assets, vehicles, or service locations—in their geographic context and analyze them alongside other map layers.

[!INCLUDE [Fabric feature-preview-note](../../includes/feature-preview-note.md)]

> [!IMPORTANT]
> Microsoft will deprecate ontology integration in Fabric Maps (both old and new experiences) on **March 31, 2027**.
>
> Existing map layers that use old-experience ontologies continue to work until **March 31, 2027**. After that date, ontology layers won't load data, and Fabric Maps won't support adding new ontology data sources or layers. Saved maps remain intact—no ontology layers or data sources are automatically deleted or migrated.
>
> To keep your maps working, recreate affected layers directly from a lakehouse or an eventhouse (KQL database). See [Recreate ontology layers from a lakehouse or an eventhouse](#recreate-ontology-layers-from-a-lakehouse-or-an-eventhouse).

## Recreate ontology layers from a lakehouse or an eventhouse

There's no automatic migration from ontology layers to lakehouse or eventhouse layers. To recreate affected layers, you need edit permission on the map (at least the **Contributor** role in the workspace). If you only have view access, contact a map editor.

1. **Identify and prepare the underlying data source.** Open your ontology item to find the Lakehouse managed tables or Eventhouse (KQL database) tables, functions, or materialized views that supply the entity's spatial data. Because Lakehouse vector layers in Fabric Maps are file-backed, if your data lives in a Lakehouse table, first export and maintain it as a **GeoJSON** or **PMTiles** file in OneLake (see [Use lakehouse data in Fabric Maps](about-lakehouse-layers.md)).
1. **Connect the lakehouse or KQL database to your map.** Open your map in edit mode (or [create a new map](create-map.md)). In **Map Explorer**, select **Add**, and connect directly to the [lakehouse](add-lakehouse-layer.md) or [KQL database](create-layers-using-kusto-data.md).
1. **Recreate each layer.** For a lakehouse, expand **Files**, select your GeoJSON or PMTiles file, and choose **Show on map**. For a KQL database, select your table, function, or materialized view and configure the spatial columns (latitude and longitude, or a geometry column) by using the layer wizard. Copy the styling, tooltips, data labels, refresh interval, and filters from the existing ontology layer—ideally before **March 31, 2027**, while you can compare both layers side by side. Because GeoJSON and PMTiles layers don't support date/time filters (see [Filter data on a map](about-data-filtering.md)), apply any date/time constraints when you export the file—or use a KQL database layer instead.
1. **Remove the ontology layer and data source.** Delete the old ontology layer from **Data layers**, remove the ontology data source from **Map Explorer**, and save the map.

## Prerequisites

Before you begin, ensure that the following requirements are met:

- You have access to a Microsoft Fabric workspace.
- An [Ontology](../../iq/ontology/overview.md) item exists in the workspace.
- The ontology includes at least one entity type with spatial properties, such as latitude and longitude, or a geometry property.
- You have permission to create or edit Fabric Map items.

> [!NOTE]
> [Ontologies](../../iq/ontology/overview.md) in Fabric define business concepts as entity types, properties, and relationships, and bind them to data stored in OneLake. Fabric Maps uses these bindings to visualize entity instances spatially.

## Limitations

The following limitations apply when creating layers from ontology entities in Fabric Maps:

- **Ontology result dataset**: Supports up to 100,000 features returned by the selected entity.

## Connect a Fabric Map to an ontology

To visualize ontology entities, first connect your map to an ontology item.

1. Open an existing **Fabric Map** item.
1. In **Map Explorer**, select **Add**.
1. Select **Ontology** as the data source.

    :::image type="content" source="media/ontology/add-ontology.png" alt-text="A screenshot showing the Explorer pane in Fabric Maps showing the Fabric items tab with the Add dropdown menu expanded, listing three options: Lakehouse, KQL database, and Ontology (preview), with Ontology (preview) highlighted.":::

1. Choose the ontology item you want to connect to.
1. Select **Add**.

    :::image type="content" source="media/ontology/catalog.png" alt-text="A screenshot showing the OneLake catalog dialog titled Choose the data you want to connect with. A table lists ontology items with columns for Name, Owner, Refreshed, Location, Endorsement, and Sensitivity. An item is selected with a green checkbox. An Add button highlighted with a red border and a Cancel button appear in the bottom right corner.":::

After the connection is established, the entity types defined in the ontology appear in the explorer pane and are available for visualization.

## Configure spatial properties for an entity type

To display ontology entities on the map, you must specify which ontology properties represent spatial coordinates or geometry.

1. In the entity type list, select the entity you want to visualize.
1. Select **Show on map** to open the configuration wizard.

    :::image type="content" source="media/ontology/show-on-map.png" alt-text="A screenshot showing the Explorer pane in Fabric Maps displaying a tree view under OneLake with an expanded Ontology item listing entity types. A three-dot menu button next to the entity that is selected revealing a context menu with the option Show on map.":::

1. **Select an Ontology entity**, then select the **Next button**.
1. In the **Configure spatial properties** step, map the ontology properties to spatial fields:
    - **Latitude**: Select the property that represents the entity's latitude.
    - **Longitude**: Select the property that represents the entity's longitude.
    **OR** Select a property that contains geometry data, if your entity uses geometries instead of separate coordinate fields.

        :::image type="content" source="media/ontology/configure-spatial-properties.png" alt-text="A screenshot showing the Configure spatial properties step of the View Ontology data on map wizard, titled Visualize Ontology entity with spatial data over time on map (Preview). The form includes a Data layer section with a Name field, a Geometry data column section with Geometry column location set to Latitude and longitude data locate on separate columns, Latitude column set to Latitude, and Longitude column set to Longitude, and a Data refresh section with Data refresh interval set to Disable auto refresh. The left sidebar shows three steps: Select an Ontology entity marked complete, Configure spatial properties currently active, and Review and add to map not yet started. Back and Next buttons appear at the bottom right, with the Next button highlighted to indicate it should be selected.":::

1. Select **Next**.
1. Review the configuration, then select **Add to map**.

:::image type="content" source="media/ontology/review-add-to-map.png" alt-text="A screenshot showing the Review and add to map step of the View Ontology data on map wizard, titled Visualize Ontology entity with spatial data over time on map (Preview). The left sidebar shows three steps with green checkmarks next to Select an Ontology entity and Configure spatial properties, and a filled circle next to Review and add to map indicating it's the current step. The main panel displays a summary of the configuration organized into sections. Data source shows Ontology (preview) set to AirlineOntology and Entity set to Airport. Data layer shows Name set to Airport. Geometry data column shows Geometry column location set to Latitude and longitude data locate on separate columns, Latitude column set to Latitude, and Longitude column set to Longitude. Data refresh shows Data refresh interval set to Disable auto refresh. Back and Add to map buttons appear at the bottom right, with the Add to map button highlighted to indicate it should be selected.":::

Each entity instance is rendered on the map according to the configured spatial properties.

## Explore ontology entities on the map

After the entity layer is added, you can use standard map interactions to explore and analyze your data:

- Pan and zoom to inspect entity locations at different scales.
- Overlay ontology-based layers with other vector or imagery layers.
- Use spatial context to understand relationships between ontology entities and other mapped data.

Fabric Maps is designed to add geographic context to business data, helping you move from abstract entities to real-world spatial understanding. For more information, see [Maps in Microsoft Fabric – Geospatial Insights for Real-Time Operations](https://blog.fabric.microsoft.com/en-US/blog/introducing-maps-in-fabric-geospatial-insights-for-everyone/)

## Tips and best practices

- Ensure that latitude and longitude values are stored as numeric properties in your ontology. Invalid or non-numeric values can prevent entities from rendering correctly.
- If multiple entity types share spatial properties (for example, assets and facilities), you can add each entity type as a separate layer and control their visibility independently.
- Ontology-based layers are especially useful when combined with other Fabric Maps features, such as basemaps and imagery layers, to provide additional geographic context.

> [!NOTE]
> Ontology-based layers support up to 100,000 features returned by the selected entity.  

## Next steps

To build map layers directly from supported data sources, see:

> [!div class="nextstepaction"]
> [Create layers from lakehouse data in Fabric Maps](add-lakehouse-layer.md)

> [!div class="nextstepaction"]
> [Create layers using Kusto data](create-layers-using-kusto-data.md)

> [!div class="nextstepaction"]
> [Create a map](create-map.md)

To learn more about Ontology:

> [!div class="nextstepaction"]
> [What is ontology (preview)?](../../iq/ontology/overview.md)

<!--------------------------------------------------------
> [!div class="nextstepaction"]
> [Fabric Maps layers](about-layers.md)

Explore additional ways to add and style layers in Fabric Maps.
Combine ontology-based layers with real-time or historical data to build richer geospatial analyses.
-------------------------------------------------------->
