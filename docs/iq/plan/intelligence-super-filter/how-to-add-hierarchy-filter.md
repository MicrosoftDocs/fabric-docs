---
title: Create Multi-Level Hierarchy Filters with Super Filter in Planning
description: Hierarchy filter setup in Super Filter lets you navigate multi-level data with expandable trees. Learn how to configure levels, child counts, and selection modes.
#customer intent: As a report author, I want to add a hierarchy filter to my report so that viewers can filter multi-level data like product categories or locations from a single visual.
ms.date: 12/17/2026
ms.topic: how-to
ai-usage: ai-assisted
---

# Super filter: Add a hierarchy filter

A hierarchy filter helps you browse, navigate, and filter multi-level structured data (such as product categories, geographic regions, or organizational charts) by using expandable tree structures. You can expand or collapse parent members and select values at any tier to quickly refine reports to a specific subset of data.

When to use a hierarchy filter:

* Multi-level data navigation: Explore and filter data across parent-child or multi-tier structures without needing separate filters for each level.
* Flexible parent-child selections: Select high-level parent nodes to include all nested subcategories, or select specific leaf items across different branches at the same time.
* Contextual reporting: Quickly zoom into specific operational or organizational slices while preserving visibility into where those items sit within the larger structure.

## Configure a hierarchy filter

Follow these steps to configure a hierarchy filter and enable multi-level data selection:

1. Add a **Super Filter** visual.
1. Assign dimensions to the **Category** bucket. Super Filter builds the hierarchy from top to bottom based on the order in which you add dimensions. The first dimension serves as the root parent, with each subsequent dimension adding a nested level.
1. In the **Super Filter** ribbon, select **Hierarchy** from **Quick Mode**.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/super-filter-ribbon-hierarchy-quick-mode.png" alt-text="Screenshot of the Filter ribbon with Hierarchy selected from Quick Mode for a Super Filter visual." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/super-filter-ribbon-hierarchy-quick-mode.png":::

1. Choose how to select items - by using checkboxes, radio buttons, or lists. In the **Super Filter** ribbon, go to **Properties** > **Global** > **Select Type** to set the selection interface.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/hierarchy-filter-types.png" alt-text="Screenshot of radio button, list, and checkbox options for hierarchy filters." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/hierarchy-filter-types.png":::

1. Choose parent or child items from the tree structure to update data across all related charts, tables, and matrices.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/select-parent-child-items-hierarchy-filter.png" alt-text="Screenshot of selecting categories from a hierarchy filter panel." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/select-parent-child-items-hierarchy-filter.png":::

## Hierarchy filter customizations

Use the following settings to customize the appearance and behavior of your hierarchy filter, including expand levels, indentation, child counts, and selection modes:

### Default expand to level

Set **Expand to Level** to specify how many hierarchy levels are expanded by default when the visual loads.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/default-expand-level.png" alt-text="Screenshot of the default expand to level option and expanding to the category level of the hierarchy." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/default-expand-level.png":::

### Parent child indent

Set **Parent Child Indent** to adjust the spacing between parent and child levels in the hierarchy tree.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/parent-child-indent.png" alt-text="Screenshot of the parent-child indent option set to 40." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/parent-child-indent.png":::

### Child count

Turn on the **Child Count** switch to show the total number of child items nested under each parent level. If you turn on **Child Count**, select a **Child Count Type** to define the counting method:

- **Leaf Count** – Calculates the total number of leaf elements across all nested levels.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/child-count-type-leaf-count-option.png" alt-text="Screenshot of the Child Count switch enabled with the child count type set to leaf count." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/child-count-type-leaf-count-option.png":::

- **Immediate Child** – Calculates only the direct descendants of the selected parent.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/hierarchy-filter-child-count-type-immediate-child.png" alt-text="Screenshot of the child count type set to immediate child." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/hierarchy-filter-child-count-type-immediate-child.png":::

### Select all

When you enable **Select All**, you see a master checkbox that you can use to select or clear all parent and child categories.  

Change the label that appears next to the master checkbox. For example, you can change **Select All** to **All Categories** or **Select Everything**.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/select-all-categories-option.png" alt-text="Screenshot of the Select All setting enabled with a custom label for the master checkbox in the hierarchy filter." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/select-all-categories-option.png":::

### Soft selection

When you enable **Soft Selection**, the hierarchy nodes show as partially selected with a faded or semi-transparent checkbox.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-hierarchy-filter/enable-soft-selection-option.png" alt-text="Screenshot of the Soft Selection option enabled to show partially selected hierarchy nodes with faded checkboxes." lightbox="../media/intelligence-super-filter/how-to-add-hierarchy-filter/enable-soft-selection-option.png":::
