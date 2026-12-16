---
title: Super Filter Measure Filter Setup Guide in Fabric Planning
description: Add a measure filter in Super Filter to slice data by metric thresholds with a dual-ended slider. Learn how to configure ranges and steps for faster insights.
#customer intent: As a report author, I want to add a measure filter to a Super Filter visual so that I can filter categories based on metric thresholds.
ms.date: 12/11/2026
ms.topic: how-to
---

# Super filter: Add a measure filter

A measure filter combines a dual-ended numeric range slider with categorical or hierarchical dimensions (such as products, locations, or organizational levels), so you can filter data based on calculated metric thresholds.

When to use a measure filter:

* Quick, exploratory visual filtering across calculated measures alongside categorical lists or multi-level hierarchies.
* Adjust performance or value thresholds dynamically to see how specific entities (such as products, locations, or departments) shift or drop out of view as criteria change.

## Configure a measure filter

Follow these steps to set up a measure filter in your report. After you add it, you can adjust the minimum and maximum slider handles to dynamically filter data based on metric thresholds.

1. Add a **Super Filter** visual.
1. Assign a categorical dimension or multiple dimensions to form a hierarchy to the **Category** bucket. When you add a single category, Fabric creates a Facet filter. If you add multiple dimensions, it converts to a Hierarchy filter.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-measure-filter/single-multi-category-assignment.png" alt-text="Screenshot of single category facet filter and hierarchy filter created for multiple categories." lightbox="../media/intelligence-super-filter/how-to-add-measure-filter/single-multi-category-assignment.png":::

1. Assign a measure to the **Others** field to add a slider for filtering metric values.
1. In the **Super Filter** ribbon, select **Measure** from **Quick Mode**.
1. Drag the start or end handles on the dual-ended slider to set the minimum and maximum measure thresholds. If a category's measure value falls inside the selected slider range, its checkbox is automatically selected.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-measure-filter/drag-measure-slider-handle.gif" alt-text="Animation showing a pie chart changing according to the measure filter selections." lightbox="../media/intelligence-super-filter/how-to-add-measure-filter/drag-measure-slider-handle.gif":::

## Measure filter customizations

To customize the measure filter, select **Properties** in the **Super Filter** ribbon, and then go to **General** > **Global** for slider range settings.

Use the options in the **Hierarchy** section to customize how parent and child levels appear in your filter.

Customize the filter appearance from the **Style** tab.

### Range

Controls how the slider filters your metric values:

* **Between**: Restricts data to a custom range using both start (minimum) and end (maximum) handles.
* **Less than or equal to**: Sets a single upper limit, showing only values below or equal to the selected threshold.
* **More than or equal to**: Sets a single lower limit, showing only values at or above the selected threshold.

### Step

Sets the interval size (for example, increments of 10, 100, or 1,000) that the slider snaps to when dragged, ensuring smooth and meaningful steps for your dataset.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-measure-filter/range-step-measure-filter-setting.png" alt-text="Screenshot of range and step settings in the properties pane of the measure filter." lightbox="../media/intelligence-super-filter/how-to-add-measure-filter/range-step-measure-filter-setting.png":::

### Select type

Set the interface to select items from the hierarchy. Select **Checkbox** or **List**.

### Enable dropdown

When you turn on the **Enable Dropdown** option, the full hierarchy stays collapsed until you open the dropdown to view and select categories. This feature keeps large hierarchies from taking up dashboard space until you need the filter.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-measure-filter/enable-dropdown-option.gif" alt-text="Animation showing the enable dropdown option and opening the filter pane by selecting the dropdown icon." lightbox="../media/intelligence-super-filter/how-to-add-measure-filter/enable-dropdown-option.gif":::

### Default expand to level

Sets how many hierarchy levels are expanded automatically when the filter or visual first loads, keeping deeper branches collapsed until a user expands them.

### Parent-child indent

Adjusts the horizontal indentation between parent and child nodes so nested levels are visually distinct and easy to scan.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-measure-filter/parent-child-indent-setting.png" alt-text="Screenshot of setting the parent child indent to 50 pixels." lightbox="../media/intelligence-super-filter/how-to-add-measure-filter/parent-child-indent-setting.png":::

### Child count

Shows or hides the number of child items associated with each parent node so users can see branch size at a glance.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-measure-filter/child-count-setting-measure-filter.png" alt-text="Screenshot of enabling the child count for each hierarchy level." lightbox="../media/intelligence-super-filter/how-to-add-measure-filter/child-count-setting-measure-filter.png":::

### Child count type

Specifies what the child count reflects, such as total direct (immediate) or leaf-level children.
