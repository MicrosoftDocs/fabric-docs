---
title: Add a Calendar Heatmap to Super Filter in Planning
description: Calendar heatmaps in Super Filter use color gradients to reveal patterns over time. Follow these steps to configure Date Picker mode and set your color scale.
#customer intent: As a business analyst, I want to see daily measure values on a calendar, so that I can identify peak performance days and seasonal dips at a glance.
ms.date: 12/18/2026
ms.topic: how-to
---

# Super filter: Add a calendar heatmap

The Calendar Heatmap provides a visual representation of data values for specific dates using color gradients. By adjusting color intensity based on your underlying measure values, it helps you quickly spot patterns, trends, and anomalies over time, such as identifying peak performance days or seasonal dips at a glance.

## Configure a heatmap

Set up your calendar heatmap by binding a date field and a measure to the Super Filter, switching to Date Picker mode, and choosing a supported calendar view. You can then customize the color scale and decide whether colors adapt dynamically to the visible timeframe or span the entire dataset.

1. Add a **Super Filter** visual.
1. Assign a date field to the **Category** bucket. Select **More options** (...) and ensure that **Date** is selected. Don't select **Date Hierarchy**.
1. Assign a measure to the **Others** bucket. The first measure added determines the values used to apply the heatmap's color gradient.
1. In the **Super Filter** ribbon, select **Calendar** > **Month**, **Month Range**, **Year**, **Week**, or **Day** from **Quick Mode**. The **Day** view requires a date dimension that contains a timestamp. In this example, use **Month**. To learn more about calendar filter modes, see [How to add a calendar filter](./how-to-add-calendar-filter.md). Super Filter applies the heatmap based on the measure assigned to the **Others** bucket.


    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/super-filter-quick-mode-calendar-month.png" alt-text="Screenshot of selecting Calendar > Month from Quick Mode in the Super Filter ribbon." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/super-filter-quick-mode-calendar-month.png":::

1. Expand the **Heat Map** section to customize the color scale.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/heatmap-color-scale-settings.png" alt-text="Screenshot of the color gradient settings in the Heat Map section of Super Filter properties." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/heatmap-color-scale-settings.png":::

1. By default, Super Filter calculates the heatmap color scale across the entire dataset. To scale colors dynamically based only on the currently visible period (such as the active year or month in the calendar filter), turn on **Contextual Heatmap**.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/enable-contextual-heatmap.png" alt-text="Screenshot of the Contextual Heatmap toggle turned on in the Heat Map section of the Super Filter properties pane." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/enable-contextual-heatmap.png":::

## Calendar heatmap customizations

Use calendar customization options from the **General** tab of the properties pane to fine-tune how you navigate and display dates in your calendar heatmap.

### Calendar view

Select how dates are grouped and navigated in the calendar filter:

* **Month**: Select days within individual months.
* **Month Range**: Select across a range of months.
* **Year**: Select months within a year.
 * **Week**: Select calendar weeks within a year.
* **Multi Year**: Navigate and select across multi-year calendar modes.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/calendar-filter-view-mode-options.png" alt-text="Screenshot of the Calendar View options in the calendar filter: Month, Month Range, Multi Year, Year, and Week." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/calendar-filter-view-mode-options.png":::

### Month count

When **Calendar View** is set to **Month**, use **Month Count** to specify how many months appear in the filter.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/month-count-option-calendar.png" alt-text="Screenshot of setting the month count to two to show the calendar for March and April." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/month-count-option-calendar.png":::

### Calendar controls

Turn on **Calendar Controls** to switch calendar modes directly in the UI, including selecting **Month Range** or **Multi-Year** modes by picking **Month** or **Year** from the dropdown and enabling its toggle.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/calendar-controls-option.png" alt-text="Screenshot of the Calendar Controls toggle turned on, with a Month or Year dropdown to switch calendar modes in the heatmap filter." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/calendar-controls-option.png":::

### Today navigation

**Today Navigation** shows a Today button in the UI that jumps directly to the current date without manual scrolling.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/today-navigation-option.png" alt-text="Screenshot of the today navigation option and the today button in the heatmap filter." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/today-navigation-option.png":::

### Days off

Use the **Days Off** option to highlight weekends (defaulting to Sunday and Saturday), or pick custom off days from the **Days** dropdown. The filter doesn't show off days if the **Days Off** toggle is turned off.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/calendar-heatmap-days-off-option.png" alt-text="Screenshot of enabling the days off toggle and selecting Friday and Saturday." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/calendar-heatmap-days-off-option.png":::

### Display week number

Select **Display Week Number** to show the week number alongside each row in the calendar filter.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/display-week-number-option.png" alt-text="Screenshot of enabling the Display week number option and showing the week for each row." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/display-week-number-option.png":::

### Days header

Select **Days Header** to show the day of the week at the top of each column in the calendar filter.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/days-header-option.png" alt-text="Screenshot of the days header option to display the day of the week in the top row of the calendar." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/days-header-option.png":::

### Display dates

This setting shows the day of the month inside each cell in the calendar filter. If you disable this option, Super Filter only shows the measure value.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/display-dates-option.png" alt-text="Screenshot of disabling the display dates option and showing only the measure values in the calendar." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/display-dates-option.png":::

### Rotate layout

Select the **Rotate Layout** option to change the orientation of the calendar.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/rotate-layout-option.png" alt-text="Screenshot of the rotate layout option with the calendar orientation changed." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/rotate-layout-option.png":::

### Hide footer

By default, the footer displays the count of selected dates in the calendar. Turn on **Hide Footer** to hide it.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/hide-footer-option.png" alt-text="Screenshot of the hide footer option and the calendar footer showing the number of dates selected." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/hide-footer-option.png":::

### Round date container

By default, calendar cells appear as rectangular boxes. Select **Round Date Container** to display date and measure values inside circular containers.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-heatmap/round-date-container-option.png" alt-text="Screenshot of enabling the round date container option and showing the calendar cells in circular containers." lightbox="../media/intelligence-super-filter/how-to-add-calendar-heatmap/round-date-container-option.png":::
