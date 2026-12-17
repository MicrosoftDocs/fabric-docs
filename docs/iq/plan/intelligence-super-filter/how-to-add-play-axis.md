---
title: Add a Play Axis to Super Filter Visuals in Planning
description: Use a Super Filter play axis to cycle through dates or categories automatically. Learn how to set it up and customize time delay, axis type, and looping.
#customer intent: As a report author, I want to add a play axis to my dashboard so that I can animate trends over time without manually changing filters.
ms.date: 12/15/2026
ms.topic: how-to
---

# Super filter: Add a play axis

A play axis is an automated timeline or category player that cycles sequentially through data points. It dynamically updates connected visuals to animate trends and progressions over time.

When to use a play axis:

* Automated storytelling and presentations where metrics evolve across dates, quarters, or sequential categories.
* Observing longitudinal patterns, seasonal shifts, and step-by-step progressions without manually clicking through filters.

## Configure a play axis

Follow these steps to set up a play axis in your dashboard. Once added, you can use the playback controls to automatically cycle through your data or step forward and backward manually.

1. Add a **Super Filter** visual.
1. Assign a dimension field to the **Category** bucket.
1. In the **Super Filter** ribbon, select **Play Axis** from **Quick Mode**.
1. Go to **Super Filter** properties and set the **Axis Type** to **Progress Bar**.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-play-axis/axis-type-progress-bar-properties.png" alt-text="Screenshot of setting the axis type to progress bar from the properties side pane." lightbox="../media/intelligence-super-filter/how-to-add-play-axis/axis-type-progress-bar-properties.png":::

1. In the **Style** tab, go to **Interaction States** to set the icon color.
1. In the **Toolbar** tab, set **Display Type** to **Fixed Toolbar** to show a title. Then customize the title text and background colors as needed.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-play-axis/toolbar-settings-fixed-option.png" alt-text="Screenshot of the fixed toolbar option and setting the text and background colors." lightbox="../media/intelligence-super-filter/how-to-add-play-axis/toolbar-settings-fixed-option.png":::

1. Select the **Play** button to automatically step through each value in the sequence. Select **Pause** to stop on a specific data point.

    :::image type="content" source="../media/intelligence-super-filter/how-to-add-play-axis/play-axis-category-change.gif" alt-text="Animation showing how filter categories automatically change and the dashboard updates based on the category." lightbox="../media/intelligence-super-filter/how-to-add-play-axis/play-axis-category-change.gif":::

## Play axis customizations

To customize playback speed, looping behavior, or control layout, go to the **Super Filter** ribbon, select **Properties** > **General** > **Global** for individual settings.

### Time delay

Specify the number of seconds the play axis pauses on each category before switching to the next item in the sequence.

Use this feature for:

* Shorter delays (1–2 seconds): Quickly scanning large datasets or long timelines to observe overarching trends.
* Longer delays (4–5+ seconds): Giving viewers sufficient time to read detailed numbers and visual updates during live presentations.

### Axis type

Choose the visual layout style for the play axis control from **Axis Type**:

* **Progress Bar**: Displays a continuous track that fills proportionally as playback advances through the sequence.
* **Label**: Shows a clean, compact display highlighting only the active category name alongside playback buttons.
* **Tabs**: Renders each category as an individual tab.
* **Tick**: Displays discrete tick marks along the track to represent individual steps in the timeline.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-play-axis/axis-type-setting.png" alt-text="Screenshot of the different axis types and the axis type setting options." lightbox="../media/intelligence-super-filter/how-to-add-play-axis/axis-type-setting.png":::

### **Loop**

Select the **Loop** option to continuously restart the sequence from the beginning once the play axis reaches the final data point. When disabled, playback stops automatically at the end of the timeline or category list.

### Auto start

When you enable **Auto Start**, the play axis automatically cycles through values when the report page loads.

Use this feature for:

* Live wallboard displays, kiosk dashboards, or executive monitoring screens that require hands-free operation.
* Presentations where immediate visual motion highlights key trends when you open a slide.
  
### Display stop button

Turn on **Display Stop Button** to add a stop control to the playback toolbar. Unlike Pause, which holds the play axis on the current category, selecting Stop halts playback and resets the selection back to the first item in the sequence.

:::image type="content" source="../media/intelligence-super-filter/how-to-add-play-axis/display-stop-button-play-axis.png" alt-text="Screenshot of the option to display a stop button on the play axis." lightbox="../media/intelligence-super-filter/how-to-add-play-axis/display-stop-button-play-axis.png":::

### Cumulative selection

Turn on **Cumulative Selection** to retain previously played categories in the active filter selection as the play axis advances through the sequence, rather than filtering to only a single category at a time.

Use this feature for:

* Year-to-date (YTD) or running total analysis: Watching cumulative revenue, pipeline, or volume build up month over month.
* Sequential storytelling: Comparing how adding new regions, segments, or product lines progressively contributes to the overall total.
