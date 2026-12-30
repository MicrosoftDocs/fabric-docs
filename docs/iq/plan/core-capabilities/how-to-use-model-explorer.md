---
title: Model Explorer Guide for Planning Data Analysis
description: Explore planning models in a pivot-style grid built for fast answers. Compare measures, explain changes, and spot anomalies. See how Model Explorer works.
#customer intent: As a financial analyst, I want to explore semantic model values in a pivot-style grid so that I can analyze data without exporting it to Excel or writing SQL queries.
ms.date: 12/23/2026
ms.topic: how-to
---

# Explore planning models

Model Explorer lets you interactively inspect, compare, and analyze numbers from your semantic model and planning sheets, without exporting data to Excel for pivot tables or writing SQL queries. You can pick any cell in the grid to compare values, explain changes, or spot anomalies in place.

When you first bring a semantic model into a workspace or implementation, you often need a fast way to explore its values before building full reports or planning views. Model Explorer provides a dedicated pivot-style grid for exploring model data directly.

## Prerequisite

Connect or add a semantic model to the plan item.

## Get to know the workspace

Spend a few minutes getting familiar with the comparison controls, composition pane, and analysis panels before diving into deeper model checks.

1. Open the **Explorer** side pane and select **Explore** from the **Data** section to open the Model Explorer.
1. Assign row and column dimensions to the corresponding data wells.
1. Drag your primary measure into **Values** to set the analysis baseline. The grid only displays the measures you add to the **Values** bucket. To run side-by-side comparisons and variance calculations, add secondary measures to **Compare Values**.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/assign-data-open-explorer-pane.png" alt-text="Screenshot of assigning measures to the Values and Compare Values data wells." lightbox="../media/core-capabilities/how-to-use-model-explorer/assign-data-open-explorer-pane.png":::

1. Use the **Explore** ribbon to access analysis options such as comparison, composition, drill through, and trend.
1. Change the default grid layout to **Tree** to view hierarchical relationships and contributions.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/tree-view-option.png" alt-text="Screenshot of the tree view layout." lightbox="../media/core-capabilities/how-to-use-model-explorer/tree-view-option.png":::

1. Select the **Expand** icon at the far right of the ribbon to reveal all feature labels, or collapse the ribbon to give the grid more room.
1. Format the grid by toggling row and column totals, setting number scaling from **Quick Format**, and adjusting decimal precision. Select a cell from the grid to enable analysis features such as Composition, Drill Through, Trend, Distribution, Decomposition, and Relationship.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/layout-number-formatting-analysis.png" alt-text="Screenshot of the ribbon with number formatting options like scaling and analysis options such as composition and drill through." lightbox="../media/core-capabilities/how-to-use-model-explorer/layout-number-formatting-analysis.png":::

1. Select the double-arrow icon at the far right below the ribbon to open filter panels for each dimension. From there, apply basic filters, set advanced conditions, or rank members with Top N.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/enable-filters-select-dimensions.png" alt-text="Screenshot of enabling the filter pane and selecting dimension categories from each panel." lightbox="../media/core-capabilities/how-to-use-model-explorer/enable-filters-select-dimensions.png":::

1. Select **Configure Table** to customize the explorer grid. Choose **Full** view to show every measure, or **Compressed** view to hide variance columns. Turn on **Show Title** to display the assigned dimensions and measures at the top. Turn on **Rotate Column Header** to make column headers vertical.

   :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/configure-table-options.png" alt-text="Screenshot of configure table options such as full and compressed view and headers rotated vertically." lightbox="../media/core-capabilities/how-to-use-model-explorer/configure-table-options.png":::

## Compare measures

Comparisons let you evaluate every measure in the grid against a reference without creating separate "vs. prior year" measures or writing manual offset formulas. Select the gear icon on the **Comparison** control in the toolbar to select a comparison type and toggle output columns.

### Comparison against another period, measure, or selection

* **Prior period**: Compares values against earlier periods by shifting the measure according to **Offset** and **Period**. Variance fields populate only when matching prior data exists; for example, 2024 variance fields remain blank because the sample dataset lacks 2023 data.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/prior-period-comparison-option.png" alt-text="Screenshot of comparing values from the previous year by setting the offset to -1 and period to year." lightbox="../media/core-capabilities/how-to-use-model-explorer/prior-period-comparison-option.png":::

* **Baseline measure**: Compares values against a measure assigned to the **Compare Values** data well, for example, measuring actuals against a baseline or cost measure.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/baseline-comparison-configuration.png" alt-text="Screenshot of comparing sales amount with COGS by using the baseline measure option." lightbox="../media/core-capabilities/how-to-use-model-explorer/baseline-comparison-configuration.png":::

* Freeze selection: Compares against a frozen filter selection (for example, isolating a specific channel against all channels).

### Comparison against the grid itself (instant calculation)

* **% of parent**: Compares against the immediate parent row and calculates the percentage contribution to the parent.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/percentage-parent-comparison.png" alt-text="Screenshot of the percent of parent comparison option." lightbox="../media/core-capabilities/how-to-use-model-explorer/percentage-parent-comparison.png":::

* **% of grand total**: This comparison option displays each row's share of the active column's total (such as Grand Total, 2025, or 2026 Total), with each period's top-level *All* and *Channel* rows equaling 100.00%.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/percentage-grand-total-comparison.png" alt-text="Screenshot of the percentage of grand total comparison option." lightbox="../media/core-capabilities/how-to-use-model-explorer/percentage-grand-total-comparison.png":::

* **None**: Displays base values only while still supporting rank.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/rank-none-comparison.png" alt-text="Screenshot of the ranking option when comparison is set to none." lightbox="../media/core-capabilities/how-to-use-model-explorer/rank-none-comparison.png":::

### Available output columns

Depending on the selected comparison type, you can enable the following columns. Unavailable outputs appear disabled with an explanation:

* Value: The measure value itself.
* Rank: Position among siblings (where `1` is largest).
* Delta: Current value minus the reference value.
* Delta %: Percentage change relative to the reference.
* Percent: Share relative to parent or total.
* Index: Indexed value relative to the reference (`100` as baseline; `108` indicates 8% above).

## Analyze measure composition

**Composition** ("What is this number made of?") shows how the selected cell breaks down across a chosen dimension (such as country or product).

1. Select a cell to analyze and select **Composition** to open the composition side pane.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/select-cell-composition-side-pane.png" alt-text="Screenshot of selecting a cell and selecting the Composition option." lightbox="../media/core-capabilities/how-to-use-model-explorer/select-cell-composition-side-pane.png":::

    The **Summary** tab shows the following metrics:

    * **Total**: The combined value of the selected cell across all breakdown members.
    * **Top Share**: The percentage of the total value held by the single largest member, for example, *Home Appliances*.
    * **K80**: The number of top members needed to reach 80% of the total value (a low count signals concentration; a high count signals an even spread).
    * **HHI**: The Herfindahl-Hirschman Index measuring overall concentration (calculated from squared member shares, where higher values indicate greater concentration).
    * **Member shares**: The contribution of each individual dimension category (member) expressed as a percentage of the total.

1. Select a dimension category to drill down and display the contribution of child members under the selected category. For example, when you select the Home Appliances product category, the composition window shows the values for child categories such as *Refrigerators*, *Lamps*, and *Microwaves*.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/drill-down-product-sub-category.png" alt-text="Screenshot of the drill down option for the Home appliances category showing all the subcategory contributions." lightbox="../media/core-capabilities/how-to-use-model-explorer/drill-down-product-sub-category.png":::

1. Select a different dimension from **Breakdown** to update the drill-down.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/change-breakdown-dimension.png" alt-text="Screenshot of changing the breakdown dimension in the composition side pane." lightbox="../media/core-capabilities/how-to-use-model-explorer/change-breakdown-dimension.png":::

1. Select the **Pareto & ABC** tab to analyze how evenly or unevenly a selected cell's total value is distributed across breakdown members.

    **Pareto Metrics**

    * Top 20% share: The percentage of the total value held by the top 20% of members. Higher values indicate that a small subset of members drives most of the result.
    * Gini: Measures overall distribution inequality across members from `0` (equal distribution across all members) to `1` (maximum concentration in a single member). Higher values indicate greater concentration.

    **ABC Classification**

    Members are ranked from highest to lowest value and grouped by cumulative share of the total:

    * Class A (up to 80%): Top-contributing members that account for the first 80% of the value.
    * Class B (up to 95%): Mid-tier members that bring cumulative value from 80% up to 95%.
    * Class C (remainder): Remaining members making up the final 5%, typically representing lower-value or long-tail contributors.

    Each bar in the chart represents the contribution of each dimension category to the total. The line represents the cumulative contribution.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/abc-pareto-analysis.png" alt-text="Screenshot of the Pareto and ABC tab showing the Hold and GINI metrics and the ABC analysis." lightbox="../media/core-capabilities/how-to-use-model-explorer/abc-pareto-analysis.png":::

1. Select a bar to drill down and view the contribution of child categories. For example, select the *Audio* bar to view analysis metrics for contributing categories such as *Bluetooth Headphones*, *MP4 & MP3*, and *Recording Pen*.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/pareto-drill-down.png" alt-text="Screenshot of the drill down option the Pareto and ABC tab showing the subcategories under the Audio category." lightbox="../media/core-capabilities/how-to-use-model-explorer/pareto-drill-down.png":::

1. Repeat the steps to drill down further, or select a category under *Drill-down* to roll up to its parent category.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/roll-up-option.png" alt-text="Screenshot of the drill down hierarchy shown in the Pareto and ABC tab." lightbox="../media/core-capabilities/how-to-use-model-explorer/roll-up-option.png":::

## Trace the measure shift

**Attribution** ("Who caused the change?") displays Actual, Reference, and Delta, a waterfall chart of upward and downward drivers, and a Contributors table (controlled by Top K) showing each member's contribution to the change, including new or discontinued members.

1. Add a reference measure to the **Compare Measures** data well and [set up a comparison](#compare-measures). In this example, use **Prior Period**.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/prior-period-comparison-setup.png" alt-text="Screenshot of setting up a prior-period comparison." lightbox="../media/core-capabilities/how-to-use-model-explorer/prior-period-comparison-setup.png":::

1. Select a cell and select **Attribution**. The breakdown chart shows how each member of the breakdown dimension contributes to the change between the selected value and the reference value. In this example, it shows how each product subcategory contributes to the difference between the *Home Appliances* total in 2026 and 2025 (prior period).

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/attribution-break-down-chart.png" alt-text="Screenshot of selecting the 2026 total for Home Appliances and the attribution side pane." lightbox="../media/core-capabilities/how-to-use-model-explorer/attribution-break-down-chart.png":::

1. Use the up and down arrows in **Top K** to show more or fewer members in the breakdown.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/change-top-ranking-breakdown.png" alt-text="Screenshot of using the Top K option to show five child categories in the breakdown chart and table." lightbox="../media/core-capabilities/how-to-use-model-explorer/change-top-ranking-breakdown.png":::

1. Change which dimension the breakdown uses from the **Breakdown** control. You can select a dimension from the semantic model even if you don't add it to the explorer grid.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/change-breakdown-dimension-attribution.png" alt-text="Screenshot of selecting customer type as the breakdown dimension and the attribution graph and table being updated." lightbox="../media/core-capabilities/how-to-use-model-explorer/change-breakdown-dimension-attribution.png":::

## Spot outliers across sibling categories

**Distribution** ("Is any member far from the rest?") summarizes spread using median, IQR, MAD, and outlier counts alongside a graph and member table with rank and `z`-score (`z = 0.6745 × (x − median) / MAD`). A single large member doesn't mask the rest of the distribution because it relies on median and rank-based statistics.

Select a cell and select **Distribution** to show the spread and associated metrics.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/distribution-pane-graph-table.png" alt-text="Screenshot of the Distribution side pane showing median, IQR, and MAD metrics with a graph and ranked member table." lightbox="../media/core-capabilities/how-to-use-model-explorer/distribution-pane-graph-table.png":::

### What the numbers mean

* Median (45.83M): The middle value when categories are sorted from lowest to highest. Half of the categories fall below 45.83M, and half fall above it.
* IQR — Interquartile Range (76.6M): The width of the middle 50% of values (Q3 − Q1). It shows how wide the core spread is without letting the very lowest or highest categories dominate.
* MAD — Median Absolute Deviation (37.09M): The typical distance of each category from the median (`median(|x − median|)`). It's a safer measure of spread than standard deviation because one giant category doesn't skew the metrics.
* Outliers (0): How many categories are far enough from the median (using the robust z-score rule in your Distribution panel) to count as unusual.

### How to read the graph

The graph shows how SalesAmount is spread across ProductCategoryName members (7 blue dots, roughly spanning from near 0M to around 160M). None of them are extreme enough to be flagged as outliers.

* Blue dots: Each category's SalesAmount along the horizontal axis.
* Shaded gray box: The middle 50% range (IQR), spanning from roughly 10M to 90M.
* Vertical line inside the box: The Median (45.83M).
* Horizontal line and outer dots: The full range from the smallest category to the largest. Even though the top dot is well above the box, it isn't far enough past the spread threshold to trigger an outlier count.

## Break down by level

**Decomposition** ("How does it break down, level by level?") renders an interactive tree view where you choose how each level splits (such as Lowest Member or Highest Member) and pick fields step by step (such as countries, channels, products, or calendar periods). Expand the view full-screen to trace long branches and review findings.

1. Select a cell in the explorer grid, then choose **Decomposition** to analyze its breakdown.
1. In the **Decomposition** side pane, select the dimension from the dropdown to view the decomposition tree.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/decomposition-select-dimension.png" alt-text="Screenshot of selecting the ContinentName dimension for decomposition." lightbox="../media/core-capabilities/how-to-use-model-explorer/decomposition-select-dimension.png":::

1. Select the arrow icon and choose another dimension to break the value down further.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/decomposition-select-additional-dimension.png" alt-text="Screenshot of selecting the promotion category dimension to further breakdown revenue." lightbox="../media/core-capabilities/how-to-use-model-explorer/decomposition-select-additional-dimension.png":::

## Track movement over time

**Trend** ("How did this number move?") displays a time-series chart with an expected range band, highlighting unusual shifts in red, paired with a period table that includes `z`-scores. The year filter is automatically lifted so you can inspect the full history, and the panel notes when it does.

Select a cell in the Model Explorer grid and select **Trend** on the **Explore** ribbon.

### What the chart shows

* Solid blue line (SalesAmount): Actual monthly sales over time.
* Dashed line (Reference measure): The comparison baseline (here, Prior Period) so you can see whether each month is ahead or behind.
* Shaded band (Expected range): The normal corridor around the baseline.
* Red dots (Unusual change): Months where the movement breaks outside what is typical.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/trend-year-month-grain.png" alt-text="Screenshot of a monthly sales trend chart with a prior period line, shaded expected range, and red dots marking unusual changes." lightbox="../media/core-capabilities/how-to-use-model-explorer/trend-year-month-grain.png":::

Change the chart's time grain by selecting another time period.

:::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/trend-year-quarter-grain.png" alt-text="Screenshot of selecting year quarter grain for trend analysis." lightbox="../media/core-capabilities/how-to-use-model-explorer/trend-year-quarter-grain.png":::

> [!TIP]
> To reproduce the chart in this example, [set up a **Prior period** comparison](#compare-measures).

## Compare two related metrics

**Relationship** ("Do two measures rank members the same way?") compares two measures across members plotted by a chosen dimension using a scatter plot, member table, Spearman ρ, member count, and off-fit count.

* Spearman ρ (rho): Measures how closely two metrics follow the same order (from -1 to +1). Close to +1 means high members on one metric are usually high on the other; close to 0 means little rank match; negative means they move in opposite orders.
* Member count: The number of dimension members (such as products, regions, or customers) included in the comparison.
* Off-fit count: The number of members flagged because their observed values deviate unusually far from the fitted trend.
* Residual z: Standardized residual that shows how far a member's observed relationship deviates from the expected trend (positive values sit above the trend; negative values sit below; `0.00` aligns with the fit).
* Findings: Auto-generated summary callout beneath the member table that highlights the overall rank relationship (for example, correlation and member count).

Use **Relationship** to see whether subcategories with higher revenue also tend to have higher cost of goods sold (COGS).

1. Select a cell in the Model Explorer grid, then select **Relationship** on the **Explore** ribbon.
1. In the **Relationship** side pane, select a comparison measure such as *COGS* from **Compare With**.
1. Select a dimension from **Plot By**.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/relationship-select-measure-dimension.png" alt-text="Screenshot of the Relationship pane comparing Total Revenue and Total COGS in a scatter plot across Home Appliances subcategories." lightbox="../media/core-capabilities/how-to-use-model-explorer/relationship-select-measure-dimension.png":::

### What the graph denotes

The scatter plot in the Relationship panel shows how closely Total Revenue (x-axis) and Total COGS (y-axis) move together across the eight Home Appliances subcategories. Each blue dot is one subcategory, and the dashed line represents the overall trend or fit across those points.

* Strong positive rank relationship: Subcategories with higher revenue generally also rank higher in COGS, as indicated by the Spearman ρ of +0.95 under **Findings**.
* Correlation, not causation: The chart shows association, not that revenue causes COGS or vice versa.

## Save your analysis

Bookmark key analysis views so you can reopen them later without rebuilding your filters or selections.

1. Select **My views** > **Save as new view** and enter a name that identifies the analysis.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/save-analysis-view.png" alt-text="Screenshot of the My views menu with the Save as new view option for saving an analysis." lightbox="../media/core-capabilities/how-to-use-model-explorer/save-analysis-view.png":::

1. After you save the configuration, open **My views** and select a saved view to restore its layout, filters, and data.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/switch-analysis-view.png" alt-text="Screenshot of the My views menu in Model Explorer with a saved analysis view selected to restore its layout, filters, and data." lightbox="../media/core-capabilities/how-to-use-model-explorer/switch-analysis-view.png":::

1. Select **Add to Intelligence** to export an analysis (like attribution, distribution, or composition) into a new or existing intelligence sheet, then enter a sheet name and select **Add**.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/add-intelligence-option.png" alt-text="Screenshot of the add to intelligence option to export analysis to an intelligence sheet." lightbox="../media/core-capabilities/how-to-use-model-explorer/add-intelligence-option.png":::

1. Open the intelligence sheet to access the exported data.

    :::image type="content" source="../media/core-capabilities/how-to-use-model-explorer/attribution-export-intelligence-sheet.png" alt-text="Screenshot of the exported attribution analysis data in an intelligence sheet, opened from the side pane." lightbox="../media/core-capabilities/how-to-use-model-explorer/attribution-export-intelligence-sheet.png":::

## Good to know

* Summary measures: Analysis panels work best with summary measures; complex custom DAX formulas aren't reverse-engineered into underlying components.
* Missing or zero values: A dash (`—`) indicates a blank value or division by zero. The analysis never returns `Infinity` or `NaN`.
* Signs and color: Positive and negative indicators show both sign (`+` / `-`) and color (blue for increases, red for decreases), so interpret color in context. For example, an increase in cost isn't always favorable.
* Numeric findings and "no findings": Findings include underlying statistics (such as `z`-scores) so you can verify them against the grid. Zero findings means nothing stands out.

