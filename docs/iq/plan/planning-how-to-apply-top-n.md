---
title: Apply Top n filter in Planning
description: Learn how to configure the Top N filter to display the desired number of top or bottom items based on selected ranking criteria.
ms.date: 12/24/2026
ms.topic: how-to
---

# Apply Top n filter

The Top N feature in a plan filters data to display the desired number of highest-performing, lowest-performing, or both sets of categories based on a selected measure.

By using the **Top n** option in plan, you can:

* Identify the top-performing, bottom-performing, or both sets of categories based on a selected measure.
* Filter data by specifying a value or percentage.
* Group the remaining categories into an **Others** bucket.
* Create nested and multi-level filtering rules across different hierarchy levels.
* Customize the **Others** bucket by adding or removing specific categories.

Use this feature to answer questions such as which customers contribute the most revenue or which spend categories consume the largest portion of the budget.

For example, you can use Top N to display the five products that generate the highest revenue and group all remaining products under **Others**.

## Prerequisite 

* Ensure that you have access to a planning sheet containing the data you want to explore.

## Apply a Top n filter

To apply a Top n filter to a column:

1. Select the measure column you want to analyze in the planning sheet. For example, select the **Gross Profit** column.
2. Under the **Planning** tab, select **Top n** from the **Tools** section.
3. In the **Top n** dialog box, configure the following settings:
   * Select whether to display the top, bottom, or both items.
   * Enter the number of items to display.
   * Select the ranking criteria, such as Value or percentage.
   * Select the dimension to use for ranking, such as Product Name.
4. Select **Show the rest as "Others"** to group the remaining items into an **Others** category.
5. Optionally, select **Suffix ‘Others’ with category name** to append the category name to the **Others** label.
6. Select **Apply**.

     :::image type="content" source="media/planning-how-to-apply-top-n/apply.jpg" alt-text="Screenshot of applying topn filter." lightbox="media/planning-how-to-apply-top-n/apply.jpg":::

 For example, if you select the top two products ranked by gross profit value, the sheet displays the two products with the highest gross profit. With **Show the rest as "Others"** selected, the remaining products are grouped under an **Others** row, which also indicates the number of items grouped under it.

:::image type="content" source="media/planning-how-to-apply-top-n/others.jpg" alt-text="Screenshot of others grouped in topn filter." lightbox="media/planning-how-to-apply-top-n/others.jpg":::

### Multi-level nested Top n rules

You can add multiple Top n rules to apply filters across different hierarchy levels by selecting **Add rule**.

For example, you can display the bottom two variants for each of the top five categories within the top three regions.

:::image type="content" source="media/planning-how-to-apply-top-n/nested-filter.jpg" alt-text="Screenshot of multilevel nested rules in top-n filter." lightbox="media/planning-how-to-apply-top-n/nested-filter.jpg":::

### Delete or reset Top N rules

You can delete individual Top N conditions or clear all configured conditions.

* **Delete a condition:** Select the **Delete** icon next to the rule you want to remove.
* **Reset all conditions:** Select **Reset all** to clear all configured Top N conditions.

:::image type="content" source="media/planning-how-to-apply-top-n/delete-filter.jpg" alt-text="Screenshot of delete rules in top-n filter." lightbox="media/planning-how-to-apply-top-n/delete-filter.jpg":::

### Apply Top N to a different measure

When you attempt to apply a Top N filter to more than one column or measure, a warning is displayed. When the warning message appears, select **Remove and proceed**. Then configure the new Top N filter.

:::image type="content" source="media/planning-how-to-apply-top-n/warning.jpg" alt-text="Screenshot of warning in top-n filter." lightbox="media/planning-how-to-apply-top-n/warning.jpg":::
