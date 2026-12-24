---
title: Manage an eventstream in Microsoft Fabric
description: Learn every way to manage an eventstream in Microsoft Fabric, including opening, changing settings, editing, activating and deactivating, monitoring, deleting, and automating.
author: AliciaLiMicrosoft
ms.author: ali
ms.reviewer: xujiang1
ms.topic: how-to
ms.date: 12/23/2026
ms.search.form: Eventstreams Overview
ai-usage: ai-assisted
---

# Manage an eventstream in Microsoft Fabric

After you create an eventstream, you can manage it in two places: from the **...** (more options) menu next to the eventstream in your workspace, or from the toolbar inside the eventstream. This article lists every management task, shows where to do it, and links to detailed steps.

To create or edit an eventstream, you need the Contributor role or higher in the workspace. For more information, see [Roles in workspaces](../../fundamentals/roles-workspaces.md).

## Management tasks at a glance

| Task | Workspace **...** menu | Inside the eventstream | Details |
|---|---|---|---|
| Open an eventstream | **Open** | — | [Find and open](#find-and-open-an-eventstream) |
| Add to favorites | **Favorite** | — | [Find and open](#find-and-open-an-eventstream) |
| Move to a folder | **Move to** | — | [Find and open](#find-and-open-an-eventstream) |
| View lineage | **View workspace lineage**, **View item lineage** | — | [Find and open](#find-and-open-an-eventstream) |
| View details | **View details** | — | [Find and open](#find-and-open-an-eventstream) |
| Change name, description, sensitivity label, endorsement, retention, throughput, and other settings | **Settings** | **Settings** (gear icon) on the toolbar | [Change settings](#change-settings) |
| Edit and publish changes | — | **Edit**, then **Publish** | [Edit and publish](#edit-and-publish-changes) |
| Activate/Deactivate Eventstream | — | **Activate all** / **Deactivate all**, or the toggle on a supported node | [Activate/Deactivate Eventstream](#activatedeactivate-eventstream) |
| Monitor data and status | — | **Data preview** and **Data insights** tabs | [Monitor an eventstream](#monitor-an-eventstream) |
| Set alerts | — | **Set alert** on the toolbar | [Set alerts](#set-alerts) |
| Delete an eventstream | **Delete** | — | [Delete an eventstream](#delete-an-eventstream) |
| Automate with code | — | — | [Automate management](#automate-management) |

## Find and open an eventstream

**Where:** In your workspace, select **...** (more options) next to the eventstream.

:::image type="content" source="./media/manage-eventstream/more-options-menu.png" alt-text="Screenshot that shows the more options menu for an eventstream in the workspace item list, with Open, Delete, Favorite, Move to, Settings, View workspace lineage, View item lineage, and View details." lightbox="./media/manage-eventstream/more-options-menu.png":::

- **Open**: Opens the eventstream in the editor. Select the arrow next to **Open** for more options, such as opening it in the background. An open eventstream appears on the left navigation bar so you can switch back to it.
- **Favorite**: Adds the eventstream to your favorites so you can find it quickly. Select **Unfavorite** to remove it.
- **Move to**: Moves the eventstream to a folder in the workspace.
- **View workspace lineage**: Shows how all the items in the workspace connect, so you can see where the eventstream's data comes from and goes to.
- **View item lineage**: Shows only the items upstream and downstream of this eventstream.
- **View details**: Opens the item details page. The **Overview** tab shows the description, location, when data was last updated, the owner, and the sensitivity label. The **Lineage** tab shows the item's lineage.

## Change settings

**Where:** **Settings** (gear icon) on the eventstream toolbar, or **...** > **Settings** in the workspace.

On the **Settings** pane, you can change the eventstream's name and description, sensitivity label, endorsement, retention, event throughput, maximum event size, and monitoring. For details, see [Configure eventstream settings](configure-settings.md).

## Edit and publish changes

**Where:** Inside the eventstream.

:::image type="content" source="./media/manage-eventstream/live-view-edit-button.png" alt-text="Screenshot that shows an eventstream in Live view with the Edit button highlighted, a source, stream, operator, and destination on the canvas, and events in the Data preview tab." lightbox="./media/manage-eventstream/live-view-edit-button.png":::

When you open an eventstream, it's in **Live** view. To add or change sources, transformations, or destinations, select **Edit**. Your changes take effect only after you select **Publish**.

## Activate/Deactivate Eventstream

**Where:** Inside the eventstream, in **Live** view.

To activate or deactivate all sources and destinations, select **Activate all** or **Deactivate all** on the toolbar. To activate or deactivate a single source or destination, use the toggle on its node. Not every source or destination can be deactivated, and the options for reactivating vary by node type.

For details and the list of supported nodes, see [Pause and resume data streams](pause-resume-data-streams.md).

## Monitor an eventstream

**Where:** Inside the eventstream, on the lower pane.

- **Data preview**: Select a node to see the events flowing through it.
- **Data insights**: Select a node to see its status and metrics, such as incoming and outgoing messages and bytes, over a time range you choose.

:::image type="content" source="./media/manage-eventstream/data-insights-tab.png" alt-text="Screenshot that shows the Data insights tab with incoming and outgoing message metrics for a stream in an eventstream." lightbox="./media/manage-eventstream/data-insights-tab.png":::

For details, see [Monitor the status and performance of an eventstream](monitor.md).

To send the eventstream's metrics to workspace monitoring, see [Configure eventstream settings](configure-settings.md).

## Set alerts

**Where:** Inside the eventstream. Select **Set alert** on the toolbar.

**Set alert** adds a Fabric Activator alert on the default stream or a derived stream. In **Save location**, choose an existing Activator item or create a new one. The Activator then appears as a destination in the eventstream.

For details, see [Set alerts on an eventstream](set-alerts-event-stream.md).

## Delete an eventstream

**Where:** **...** > **Delete** in the workspace.

Select **...** > **Delete**, and then select **Delete** in the confirmation dialog.

Deleting an eventstream removes its sources and transformations. Destinations, such as an eventhouse or lakehouse, aren't deleted.

When you turn on [workspace monitoring](../../fundamentals/workspace-monitoring-overview.md), Fabric creates a monitoring eventhouse and eventstream in the workspace. You can't edit or delete the monitoring eventstream directly. To delete it, turn off workspace monitoring. To send monitoring data to a custom endpoint, configure it in the workspace monitoring settings. For details, see [Send monitoring data to a custom endpoint](../../fundamentals/enable-workspace-monitoring.md#send-monitoring-data-to-a-custom-endpoint).

## Automate management

- **REST API**: To create, update, or delete eventstreams with code, use the [Eventstream REST API](eventstream-rest-api.md).
- **Git integration**: Sync your workspace to a Git repository. You can create, update, or delete an eventstream's definition in Git, and then update the workspace from Git. You can also commit eventstream changes from the workspace to Git, review diffs, and track commit history.
- **Deployment pipelines**: Deploy eventstreams across development, test, and production workspaces.

For details, see [Eventstream CI/CD - Git integration and deployment pipeline](eventstream-cicd.md).

## Related content

- [Add and manage eventstream sources](add-manage-eventstream-sources.md)
- [Add and manage eventstream destinations](add-manage-eventstream-destinations.md)
- [Configure eventstream settings](configure-settings.md)
- [Pause and resume data streams](pause-resume-data-streams.md)
