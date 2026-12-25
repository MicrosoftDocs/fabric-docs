---
title: Set an Alert on a Fabric Eventstream
description: Create and manage alert rules directly in a Fabric eventstream to send an email or Teams message, or run a Fabric activity, when events meet a condition, without switching to Activator.
#customer intent: As a data engineer, I want to set an alert directly in an eventstream so that I'm notified or an action runs when events meet a condition, without switching to Activator.
author: AliciaLiMicrosoft
ms.author: ali
ms.reviewer: xujiang1
ms.topic: how-to
ms.date: 12/24/2026
ms.search.form: Source and Destination
ai-usage: ai-assisted
---

# Set an alert on an eventstream

You can set an alert directly in an eventstream. You don't need to add an Activator destination first and then switch to Activator to configure a rule. In one pane, you choose the condition to watch for and the action to take, such as sending an email or a Teams message, or running a Fabric activity.

When you create the alert, Eventstream does the following:

- Creates the alert rule in a new or existing [Fabric Activator](../data-activator/activator-introduction.md) item.
- Adds an Activator destination to the eventstream that sends events to that item.

## Prerequisites

- Access to a workspace with Contributor or higher permissions, in a Fabric capacity or trial.

## Create an alert rule

1. Open the eventstream in **Live** view, and select **Set alert** on the **Home** toolbar.

   :::image type="content" source="./media/set-alerts-event-stream/set-alert-ribbon.png" alt-text="Screenshot that shows the Set alert button on the Home toolbar of an eventstream in Live view." lightbox="./media/set-alerts-event-stream/set-alert-ribbon.png" border="true":::

   The **Add rule** pane opens. The **Monitor** section shows the eventstream's default stream as the source.

1. In the **Details** section, enter a **Rule name**.

1. In the **Condition** section, define when the alert fires:

   | Setting | Description |
   |---|---|
   | **Check** | **On each event**: the rule fires for every event in the stream. **On each event when**: the rule fires only for events that meet the condition you define. |
   | **When** | The event field to evaluate. Only top-level fields are listed. |
   | **Condition** | The comparison to apply. Examples: **Is equal to**, **Contains**, **Begins with**, numeric comparisons, or a change in a value or state. |
   | **Value** | The value to compare against. |
   | **Add filter** | Optional. Adds more conditions that an event must also meet. |
   | **Grouping field** | Optional. A field whose values are tracked separately, for example a device ID, so that the rule is evaluated for each value. |

   For example, to get alerted when a gate scanner reports a wrong-gate scan, set **Check** to **On each event when**, **When** to *payload*, **Condition** to **Contains**, and **Value** to `WRONG_GATE`.

   :::image type="content" source="./media/set-alerts-event-stream/add-rule-condition.png" alt-text="Screenshot of the Add rule pane with a rule name and an On each event when condition that checks whether the payload contains WRONG_GATE." lightbox="./media/set-alerts-event-stream/add-rule-condition-expanded.png" border="true":::

1. In the **Action** section, choose **Select action**, and then select what happens when the condition is met:

   | Action type | Options |
   |---|---|
   | **Send notifications** | **Email** or **Teams** message. Enter the recipients, a headline, and optional notes. You can also include event fields as context. |
   | **Run Fabric activities** | Run a pipeline, notebook, Spark job, dataflow, copy job, or user data function. |
   | **Publish Business event** | Publish a business event that other items can react to. |
   | **Custom actions** | Call an external system, such as a Power Automate flow or a webhook. Select **Create custom action** to define one. For more information, see [Trigger custom actions](../data-activator/activator-trigger-power-automate-flows.md). |

   For example, select **Teams**, enter the recipient in **To**, and enter *Wrong gate scan detected* as the **Headline**.

   :::image type="content" source="./media/set-alerts-event-stream/add-rule-action.png" alt-text="Screenshot of the Action section of the Add rule pane, configured to send a Teams message." lightbox="./media/set-alerts-event-stream/add-rule-action-expanded.png" border="true":::

   For more information, see [Configure actions for Activator rules](../data-activator/rule-actions.md).

1. In the **Save location** section, choose where to store the rule:

   - **Workspace**: The workspace for the Activator item.
   - **Item**: An existing Activator item, or **Create a new item** and then enter a **New item name**.

1. Select **Create**.

   The **Alert created** pane summarizes the rule: its save location, source, condition, and action.

   :::image type="content" source="./media/set-alerts-event-stream/alert-created.png" alt-text="Screenshot of the Alert created pane that summarizes the save location, source, condition, and action of the new rule." lightbox="./media/set-alerts-event-stream/alert-created.png" border="true":::

1. Select **Done** to return to the eventstream, or select **Open** to view the rule in Activator.

## Review the Activator destination

After you create the alert, Eventstream adds an Activator destination to the eventstream. It sends events from the default stream to the Activator item that holds the rule. The destination shows a **Manage alerts** icon. Select the icon to open the **Rules** pane.

:::image type="content" source="./media/set-alerts-event-stream/activator-destination.png" alt-text="Screenshot of an eventstream in Live view with an Activator destination that shows the Manage alerts icon." lightbox="./media/set-alerts-event-stream/activator-destination.png" border="true":::

Select the destination to see its details, such as its status, workspace, Activator item, and input data format.

> [!NOTE]
> Activator supports events up to 256 KB. It skips larger events. To reduce event size, use a **Manage fields** operator before the destination.

[!INCLUDE [Manage rules](includes/manage-rules.md)]

## Related content

- [Add an Activator destination to an eventstream](add-destination-activator.md)
- [What is Fabric Activator?](../data-activator/activator-introduction.md)
- [Activator rules overview](../data-activator/activator-rules-overview.md)
- [Configure actions for Activator rules](../data-activator/rule-actions.md)
