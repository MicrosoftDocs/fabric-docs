---
title: "Treemap Filter: Visualize and Filter Hierarchical Data in Planning"
description: Add a treemap filter in Super Filter to visualize hierarchical data and filter reports by tile. Learn how to configure layouts, colors, and ranking today.
#customer intent: As a data analyst, I want to visualize hierarchical data as sized tiles so that I can quickly spot the categories that contribute most to a measure.
ms.date: 12/15/2026
ms.topic: how-to
---

# Super filter: Add a treemap filter

Use the treemap filter to visualize hierarchical data and filter reports by selecting categories. The size of each tile represents the relative value of a category, making it easy to identify major contributors while interacting with the data.

## Configure a treemap filter

Follow these steps to set up a treemap filter in your report or dashboard. Once added, you can select individual tiles or drag across multiple categories to dynamically filter data across your visuals.

1. Add a **Super Filter** visual.
1. Assign multiple dimensions or a hierarchical dimension to the **Category** bucket.
1. In the **Super Filter** ribbon, select **Treemap** from **Quick Mode**.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/select-treemap-type-assign-dimensions.png" alt-text="Screenshot showing dimensions assigned to the Category bucket and Treemap selected from Quick Mode in the Super Filter ribbon." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/select-treemap-type-assign-dimensions.png":::

1. In the **Super Filter** ribbon, go to **Properties** to customize settings such as the tile selection method. Customize the treemap colors and appearance from the **Style** tab.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-properties-tiling-method-lasso.png" alt-text="Screenshot of the Super Filter treemap Properties pane with the lasso tile selection method selected." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-properties-tiling-method-lasso.png":::

1. Select a specific tile to filter by one category.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/select-tile-bookcases-filter.png" alt-text="Screenshot of selecting a single tile to filter the bookcases category." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/select-tile-bookcases-filter.png":::

1. Select and drag to filter across multiple categories.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-drag-select-filter-multiple-categories.png" alt-text="Screenshot of filtering multiple categories: Bookcases, Paper, and Storage." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-drag-select-filter-multiple-categories.png":::

1. Assign a measure to the **Others** data well to scale tile sizes based on each category's proportional value. The treemap also shows the measure value within each tile.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/add-measure-scale-tile-category.png" alt-text="Screenshot of adding a measure to the Others data well to scale treemap tiles and show each category's value." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/add-measure-scale-tile-category.png":::

## Treemap filter customizations

To customize the visual layout and selection behavior, in the **Super Filter** ribbon, go to **Properties** > **General** > **Display & Layout**.

Use the **Style** tab to customize the appearance and tile colors.

Go to the **Data** tab to configure ranking, number formatting, and other data-driven options.

### Tiling method

Controls how the treemap layout arranges category tiles within the visual area. Select a layout style based on your visualization preferences:

* Squarified: (Default) Renders tiles with aspect ratios close to a square, making relative sizes easier to compare visually.
* Binary: Recursively splits the visual area into balanced horizontal and vertical sub-sections.
* Slice: Divides categories into horizontal stacked rows.
* Dice: Divides categories into vertical side-by-side columns.
* Alternating column: Alternates between horizontal rows and vertical columns across nested hierarchy levels.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-layout-type-options.png" alt-text="Screenshot of supported layout options such as Squarified, Binary, Slice, Dice, and Alternating column." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-layout-type-options.png":::

### Lasso type

Set the **Lasso Type** to **Inclusive** to display the selected categories in the related table, matrix, or chart visuals.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/lasso-type-inclusive-option.png" alt-text="Screenshot of setting the lasso type setting to inclusive and showing only the selected categories in the table visual." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/lasso-type-inclusive-option.png":::

Set **Lasso Type** to **Exclusive** to filter out the selected categories and display all other data in your connected visuals.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-lasso-type-exclusive-option.png" alt-text="Screenshot of setting the lasso type to exclusive and showing only the unselected categories in the table visual." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-lasso-type-exclusive-option.png":::

### Category color

Customize your treemap's category colors by selecting individual shades manually or importing a custom palette through a theme URL. In the **Properties** pane, go to **Style** > **Layout Style** to customize the appearance of the treemap.

**Canvas theme**: Select **Edit Colors** to set colors for each dimension category.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-colors-canvas-theme.png" alt-text="Screenshot of using Edit Colors with the Canvas theme option to set colors for each treemap category." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-colors-canvas-theme.png":::

**Theme URL**: Select **Edit Colors** to launch the palette generator, where you can select tiles and assign custom colors using the palette icon. Copy the final theme URL and paste it into the **Configure Category Style** window to apply your custom theme.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-theme-url.png" alt-text="Screenshot of the Configure Category Style window applying treemap category colors from a custom theme URL." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-theme-url.png":::

### Space between nodes

Controls the width of the boundary lines that separate individual child categories within the treemap.

### Space between groups

Controls the width of the border or spacing that separates top-level parent categories in the treemap layout.

### Ranking

You can enable ranking for treemap categories when you add a measure to the **Others** data well.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-ranking.png" alt-text="Screenshot of the Data tab with the Ranking switch enabled and Rank Type and Value set for treemap categories." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-category-ranking.png":::

Follow these steps to configure ranking:

1. Go to the **Data** tab and enable the **Ranking** switch.
1. Set **Rank Type** to **Top** or **Bottom** to display the best- or least-performing categories.
1. Enter a count in the **Value** field to specify how many categories to display (for example, 2 for top 2 or 3 for bottom 3).
1. If you add multiple measures to the **Others** data well, the first measure determines the tile sizes. Use any additional measure to rank the categories (for example, using *Profit* to drive ranking).
1. In **Apply To**, choose the dimension (such as *Category* or *Sub-Category*) that you want to rank.
1. Categories that don't meet the ranking criteria are aggregated into an *Others* tile. Enable **Hide Others** to remove this aggregated tile from the treemap.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-ranking-configuration.png" alt-text="Screenshot of the Data tab with Ranking enabled, showing Rank Type, Value, Apply To, and Hide Others settings for a treemap." lightbox="../media/intelligence-super-filter/how-to-add-treemap-filter/treemap-ranking-configuration.png":::
