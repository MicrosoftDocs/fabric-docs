---
title: Configure rollup aggregation in a row model
description: Learn how to configure rollup aggregation in a row model template and view the results at a higher hierarchy level.
ms.date: 12/10/2026
ms.topic: how-to
---

# Configure rollup aggregation in a row model

Rollup aggregation determines how values from lower-level members are combined when you view a row model at a higher hierarchy level. Configure rollup aggregation for rows in a row model template. For example, you can use **Sum** to add salaries and wages across departments, or **Maximum** to show the highest value across those departments.

The **Aggregation** setting controls how values are aggregated across time periods, such as months, quarters, and years. The **Rollup Aggregation** setting controls how values from lower-level hierarchy members are combined when you view the row model at a higher hierarchy level.

## Configure rollup aggregation

Before you begin, ensure that you have:

- A planning sheet with a row model.
- The row model contains a template that you can edit.
- You have access to edit the planning sheet and its row model.

1. Open the planning sheet.
1. On the **Model** tab, select **Row Model**.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/open-row-model.png" alt-text="Screenshot of the Model tab with the Row Model command selected." lightbox="../media/planning-row-model/how-to-rollup-aggregation/open-row-model.png":::

1. In **Row Model**, select **Manage Template** and choose the template you want to configure from the dropdown. In this example, select the **Operating Expenses** template.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/open-operating-expenses-template.png" alt-text="Screenshot of Row Model with the template controls and the existing row hierarchy." lightbox="../media/planning-row-model/how-to-rollup-aggregation/open-operating-expenses-template.png":::

1. In the template editor, locate the **Rollup Aggregation** column. This column appears alongside the **Aggregation** column. Set the rollup aggregation for each applicable template row.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/view-rollup-aggregation-column.png" alt-text="Screenshot of the Operating Expenses template with the Rollup Aggregation column visible." lightbox="../media/planning-row-model/how-to-rollup-aggregation/view-rollup-aggregation-column.png":::

   In this example, the **Salaries & Wages** row initially uses **Sum**.

1. Select the **Rollup Aggregation** value for the row that you want to configure, and choose an option from the list. The available options include **Sum**, **Subtract**, **Product**, **Divide**, **Minimum**, **Maximum**, **First**, **Last**, **Average**, **Visible Rounding**, and **Average Excluding Zero**.

   Choose the option that matches the required calculation for the row. For example, use **Sum** to add values across lower-level members, or **Maximum** to return the numerically highest value.

## View the effect of rollup aggregation

To understand how rollup aggregation affects the result, compare the same row at a higher hierarchy level before and after changing its setting.

1. Return to the planning sheet and select the edit icon next to the Pivot selector.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/edit-pivot.png" alt-text="Screenshot of the planning sheet with the Pivot selector edit icon highlighted." lightbox="../media/planning-row-model/how-to-rollup-aggregation/edit-pivot.png":::

1. Select the **All** pivot to review the existing hierarchy view.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/select-all-pivot.png" alt-text="Screenshot of the Pivot page with the All pivot selected." lightbox="../media/planning-row-model/how-to-rollup-aggregation/select-all-pivot.png":::

1. Select the **Organizational level** pivot. If it doesn't exist, [create and save a pivot view](../planning-how-to-pivot-data.md#create-and-use-pivot-views) with that name, placing **Organization** in **Row Pivot** and **Year** in **Column Pivot**. The template is anchored at the Department level, and this pivot displays the consolidated results at the Organization level.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/select-organizational-level-pivot.png" alt-text="Screenshot of the Pivot page with the Organizational level pivot selected." lightbox="../media/planning-row-model/how-to-rollup-aggregation/select-organizational-level-pivot.png":::

1. Apply the pivot and note the values for **Salaries & Wages**. In the following example, the values are approximately -4.38 million for 2024, -4.61 million for 2025, and -4.79 million for 2026. These values reflect **Sum** across the applicable lower-level members.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-before-change.png" alt-text="Screenshot of the planning sheet showing Salaries & Wages at the Organizational level before changing rollup aggregation." lightbox="../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-before-change.png":::

1. Return to **Model** > **Row Model** and open the **Operating Expenses** template. For **Salaries & Wages**, change **Rollup Aggregation** from **Sum** to **Maximum**. Save the planning sheet.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/set-rollup-aggregation-to-maximum.png" alt-text="Screenshot of the Operating Expenses template with Rollup Aggregation changed to Maximum for Salaries & Wages." lightbox="../media/planning-row-model/how-to-rollup-aggregation/set-rollup-aggregation-to-maximum.png":::

1. Return to the planning sheet and review the same **Organizational level** pivot. The **Salaries & Wages** values change to approximately -38.68 thousand for 2024, -40.48 thousand for 2025, and -42.00 thousand for 2026. The result now reflects the maximum value across the lower-level members rather than their sum.

   :::image type="content" source="../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-after-change.png" alt-text="Screenshot of the planning sheet showing the updated Salaries & Wages values after setting Rollup Aggregation to Maximum." lightbox="../media/planning-row-model/how-to-rollup-aggregation/view-salaries-and-wages-after-change.png":::

## Understand aggregation and rollup aggregation

The two settings operate in different directions:

| Setting | What it aggregates | Example |
|---|---|---|
| **Aggregation** | Values across the columns of the view. The columns usually represent time periods, such as months, quarters, and years, but they can also hold other dimensions. | Combines monthly values into a quarterly or yearly value, or combines the values of non-time columns, such as regions, into a total. |
| **Rollup Aggregation** | Values across the rows of the view. When the view is pivoted to a higher level of the row hierarchy, it combines the lower-level member rows into the level above. | Combines department-level salaries and wages into an organization-level value. |

The result depends on the selected rollup aggregation. For example:

- **Sum** adds the values from the applicable lower-level members.
- **Maximum** returns the numerically highest value from those members.

When values are negative, the maximum is the value closest to zero. For example, the maximum of -38,000 and -42,000 is -38,000. It isn't the value with the largest absolute amount.

> [!NOTE]
> The template is anchored at the Department level in this example. When you pivot to the Organization level, the row's rollup aggregation determines how the department-level values are combined for the organization-level result.
