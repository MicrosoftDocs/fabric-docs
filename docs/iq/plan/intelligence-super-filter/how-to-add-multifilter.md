---
title: Create a Custom Multifilter Panel with Super Filter in Fabric Planning
description: Create a custom multifilter that combines radio buttons, checkboxes, toggles, and tiles in one panel. Learn how to configure and style each dimension.
#customer intent: As a report designer, I want to assign a different filter style to each dimension so that readers can interact with each category using the most suitable control.
ms.date: 12/11/2026
ms.topic: how-to
---
# Super filter: Create a custom multifilter panel

The facet filter brings together multiple report filters into one filter panel that you can configure. Customize the filter type for each dimension so you can work with categories using the control that fits best.

## Configure a facet filter

Follow the steps in this section to turn multiple separate filter controls into a single, cohesive facet panel by assigning each dimension its own filter style.

1. Add a **Super Filter** visual.
1. Assign multiple dimensions to the **Category** bucket.
1. In the **Super Filter** ribbon, select **Facet** from **Quick Mode**.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/super-filter-facet-quick-mode-category-dimensions.png" alt-text="Screenshot of selecting a facet filter and assigning dimensions to the Category data well." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/super-filter-facet-quick-mode-category-dimensions.png":::

1. In the **Super Filter** ribbon, go to **Properties** > **Style** > **Category Styling**. Configure individual filter styles such as tiles, checkboxes, and radio buttons for each dimension. Select the dimension from **Categories** and assign the filter type from **Filter Style**.

    In this example, we use radio buttons for Year, tiles for Category, toggles for the product Subcategory, and checkboxes for Location.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/category-styling-subcategory-toggle-filter-style.png" alt-text="Screenshot of Category Styling settings with the Filter Style set to Toggle for the Subcategory dimension." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/category-styling-subcategory-toggle-filter-style.png":::

1. Modify the visual styling for each filter type.

    Use the **Item Style** section to customize the appearance of individual filter items. For example, you can change the background color of selected items, adjust the font size, or apply bold styling to emphasize certain categories.

    Customize each dimension's filter panel header by adjusting the **Category Header Style** controls to give each filter type (such as radio buttons, tiles, toggles, or checkboxes) a distinct header appearance.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/filter-item-category-header-style-settings.png" alt-text="Screenshot of Item Style and Category Header Style settings customizing the appearance of each filter type." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/filter-item-category-header-style-settings.png":::

1. Enable **Cascade Filter** to dynamically update the options in other dimensions based on the current selection. For example, when you select the *Clothing* category, the toggle filter shows only the corresponding subcategories. This option is enabled by default.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/cascade-filter-setting.png" alt-text="Screenshot of the Cascade Filter option with the Clothing category selected and related subcategories shown in the toggle filter." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/cascade-filter-setting.png":::

## Facet filter customizations

Shape how readers filter your data by customizing facet filters to control visible filter values, selection behavior, layout, and search and sort options.

### Panel header

Show the dimension name at the top of each filter panel.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/panel-header-setting.png" alt-text="Screenshot of the panel header setting enabled to show the dimension name at the top of each facet filter panel." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/panel-header-setting.png":::

### KPI explorer view

Enable the **KPI Explorer View** option to show sort, hide, clear filter, and search controls directly within each filter panel.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/kpi-explorer-view-setting-panel-controls.png" alt-text="Screenshot of the KPI Explorer View setting enabling sort, hide, clear filter, and search controls in each filter panel." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/kpi-explorer-view-setting-panel-controls.png":::

### Data count

Show the total number of dimension categories and selected categories in each filter panel.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/filter-panel-data-count-header.png" alt-text="Screenshot showing the total and selected category counts in each dimension filter panel header." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/filter-panel-data-count-header.png":::

### Search

Turn on the **Search** toggle to show a search bar inside each panel, so users can quickly find specific dimension categories.

### Progress bar

Turn on the **Progress Bar** option to visually show the proportion of selected options relative to the total number of available options.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/progress-bar-setting.png" alt-text="Screenshot of enabling a progress bar below the header for each dimension filter." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/progress-bar-setting.png":::

### Selection state

Turn on the **Selection State** toggle to show view options that let users filter the list by *All* categories, *Selected* categories only, or *Unselected* categories only.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-multifilter/selection-state-setting.png" alt-text="Screenshot of tabs for selection states under the header for each dimension filter." lightbox="../media/intelligence-super-filter/how-to-add-multifilter/selection-state-setting.png":::

### Select all

Turn on the **Select All** toggle to enable a control to select all categories at once.
