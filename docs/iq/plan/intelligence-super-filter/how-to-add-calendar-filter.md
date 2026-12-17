---
title: Filter Reports by Day, Week, Month, or Year in Planning
description: Add a calendar filter to your report with Super Filter. Filter by day, week, month, quarter, year, or relative dates, and customize styles. Get started now.
#customer intent: As a report author, I want to add a calendar filter to my report so that viewers can filter data by a specific date or date range.
ms.date: 12/16/2026
ms.topic: how-to
---

# Super filter: Add a calendar filter

Use a traditional calendar interface for single-date, date-range, month, and year filters.

When to use a calendar filter:

* Precise filtering with fixed start and end dates (for example, selecting exactly *March 15, 2024* to *April 30, 2024*).
* Auditing specific reporting windows, such as a concrete month or quarter.

## Configure a calendar filter

Follow these steps to set up a calendar filter in your report. After you add it, you can select a time range or a specific date.

1. Add a **Super Filter** visual.
1. Assign a date field to the **Category** bucket. Select **More options** (...) and ensure that **Date** is selected. Don't select **Date Hierarchy**.
1. In the **Super Filter** ribbon, select **Calendar** > **Month Range** from **Quick Mode**. Use the month and month range views to filter continuous date ranges that span across months or exact start and end months. The calendar displays a scrollable timeline of months. Define custom date spans that cross month boundaries or select continuous monthly blocks without being restricted to selecting individual dates.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/super-filter-quick-mode-calendar-month-range.png" alt-text="Screenshot of selecting the Month Range calendar mode from the Quick Mode dropdown in the Super Filter ribbon." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/super-filter-quick-mode-calendar-month-range.png":::

1. In the **Super Filter** ribbon, go to **Properties** > **Style** > **Calendar Day Style** and **Calendar Header Style** to customize the font and colors in the calendar control.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/set-calendar-day-style-font-color.png" alt-text="Screenshot of setting the font color for calendar days from the Calendar Day Style section." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/set-calendar-day-style-font-color.png":::

1. Customize the background color for selected cells in the **Interaction States** section.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/interaction-states-selected-cell-color.png" alt-text="Screenshot of setting the selected cell color from the Interaction states section." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/interaction-states-selected-cell-color.png":::

1. Turn on the **Days Off** toggle to show weekends or designated off days in the calendar.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/enable-days-off-option.png" alt-text="Screenshot of turning on the Days Off toggle to show weekends or designated off days in the calendar." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/enable-days-off-option.png":::

1. Use the single arrows ( < / > ) to navigate between months and the double arrows ( << / >> ) to switch between years.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/navigate-months-years-select-date-range.gif" alt-text="Animation showing how to navigate between years and months and selecting a date range." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/navigate-months-years-select-date-range.gif":::

## Filter by year or multiple years

Enable **Year View** to analyze single-year performance such as seasonal trends, quarterly summaries, or annual financial reporting, or switch to **Multi Year** View to simplify year-over-year (YoY) performance comparisons across multiple years. To choose a view, in the **Super Filter** ribbon, select **Calendar** > **Year** or **Multi Year** from **Quick Mode**.

The year view displays a full-year grid showing all 12 months for a single selected year. Select specific months to show data only for those months. Double arrows let you switch between years.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/year-selection-date-picker.gif" alt-text="Animation showing how to select months across multiple years." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/year-selection-date-picker.gif":::

To enable filtering based on quarters, go to **General** > **Calendar Customization** and select **Display Quarter**. When you select a specific quarter, Super Filter automatically selects all months in that quarter. You can also select individual months.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/enable-quarter-filter.png" alt-text="Screenshot of the Display Quarter option selected under General > Calendar Customization in Super Filter." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/enable-quarter-filter.png":::

## Filter by week

Switch to week view for operational reporting, sprint tracking, or weekly performance monitoring. The week mode breaks down calendar periods by calendar week numbers (for example, Week 1 to Week 52) or workweek blocks, enabling you to select single or multiple week spans independently of strict month boundaries.

To choose week view, in the **Super Filter** ribbon, select **Calendar** > **Week** from **Quick Mode**. The week view displays a full-year grid showing all 52 weeks for a single selected year. Select specific weeks to show data only for those weeks. Double arrows let you switch between years.

Add an optional prefix to the week number (such as "W" or "Week") by entering text into the **Week Prefix** field under **Calendar View Settings**.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/calendar-view-settings-week-prefix-field.png" alt-text="Screenshot of the Week Prefix field under Calendar View Settings, used to add text such as 'W' before week numbers." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/calendar-view-settings-week-prefix-field.png":::

## Filter by day

Use **Day** view for granular daily reporting, timestamp tracking, and pinpointing specific dates. In this mode, explore data at the individual day level, complete with hour-by-hour layouts and measure breakdowns, or select a specific date (such as September 28, 2025) to filter exact daily snapshots.

> [!NOTE]
> Your date dimension must contain a timestamp to use day mode.

To choose day view, in the **Super Filter** ribbon, select **Calendar** > **Day** from **Quick Mode**.

Assign dimensions to the **Others** data well to display extra contextual details alongside your primary filter values.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/day-view-others-option.png" alt-text="Screenshot of the day view mode with the event name and location dimensions added to the others bucket." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/day-view-others-option.png":::

## Filter by relative dates

Enable relative date filtering to keep your reports automatically aligned with the current timeline. This mode lets users select dynamic, rolling time windows such as *Today*, *Last 30 Days*, or *Year to Date* that automatically shift as new data arrives, eliminating the need to reconfigure fixed start and end dates.

To use relative date based filtering, follow these steps:

1. Add a **Super Filter** visual.
1. Assign a date field to the **Category** bucket. Select **More options** (...) and ensure that **Date** is selected. Don't select **Date Hierarchy**.
1. In the **Super Filter** ribbon, select **Relative Date** from **Quick Mode**.
1. Select the settings icon in the date filter.
1. In the relative period configuration, select a time interval (Year, Quarter, Month, Week, or Day).
1. Set the **Calendar Type** to **Calendar** if your reporting periods follow the standard January 1 – December 31 year. If your organization's financial year starts in a month other than January (for example, April–March or July–June), or uses custom accounting periods (like 4-4-5), set the **Calendar Type** to **Fiscal**.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/relative-date-filter-configuration.png" alt-text="Screenshot of setting the time interval to quarter and calendar type to fiscal in the relative period configuration window." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/relative-date-filter-configuration.png":::

    The report filters to display data matching your configured relative window and automatically shifts as the current date changes.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-calendar-filter/apply-relative-date-filter.png" alt-text="Screenshot of using a relative date filter to show the past 12 fiscal months." lightbox="../media/intelligence-super-filter/how-to-add-calendar-filter/apply-relative-date-filter.png":::
