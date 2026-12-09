---
title: Connect a local AI agent to Activator triggers (preview)
description: Use Fabric Activator to monitor Fabric events and real-time streams, then deliver activations through a background caller to a local AI agent for investigation.
author: NiallEgan
ms.author: niallegan
ms.topic: how-to
ms.date: 12/05/2026
ms.search.form: Activator MCP polling
ai-usage: ai-assisted
---

# Connect a local AI agent to Activator triggers (preview)

Use Microsoft Fabric Activator to start an agent investigation when a condition occurs, instead of waiting for a human prompt. Activator monitors your data source around the clock. A background caller polls for new activations and delivers them to your local coding agent, which starts work when a rule fires.

For example, you can monitor:

- **Fabric events**: Investigate when a capacity approaches its throttling threshold, a job run fails, or items are created in a workspace.
- **Real-time data streams**: Respond when operational data indicates a problem, such as a device malfunction in IoT telemetry from an eventstream.

This article shows two scenarios: investigate Fabric capacity pressure and recommend actions for bicycle stations with no empty docks. For details about the polling workflow, see [Architecture](#architecture).

## Prerequisites

Before you begin, you need:

- A [Fabric workspace](../../fundamentals/workspaces.md) with permission to create Activator items. For the Bicycles scenario, you also need permission to create an eventstream.
- A coding agent that supports skills, such as GitHub Copilot CLI or the GitHub Copilot app, with skills-for-fabric installed to create and start Activator rules.
- An agent host that supports running background callers and delivering messages into your agent session.
- Access to the [Activator remote MCP server](../mcp-remote-activator.md) so the background caller can poll each Activator item you monitor.
- Access to the capacity metrics or station readings that the agent uses for its investigation.

> [!NOTE]
> Activator continues to monitor your data while your local agent is closed. However, the local agent receives and investigates activation messages only while its application and background poller are running.

## Scenario 1: Monitor Fabric events

Activator supports Fabric events, including item creation and deletion, job runs, and capacity events.

In this scenario, you configure your local coding agent to investigate capacity pressure. Activator fires when the capacity's `interactiveDelayThresholdPercentage` crosses above 80, and the agent uses capacity metrics to investigate possible causes.

You need **Capacity Admin** permissions on the capacity you want to monitor. You also need access to the [Microsoft Fabric Capacity Metrics app](../../enterprise/metrics-app.md) and a way for your agent to read the relevant metrics.

For details about capacity events and metrics, see [Explore Fabric capacity overview events](../../real-time-hub/explore-fabric-capacity-overview-events.md).

### Author the capacity rule

1. Enter the following prompt into your local coding agent. Replace `[workspace]`, `[capacity]`, and `[email]` with your own values:

    ```text
    Using skills-for-fabric, create and start an Activator alert in [workspace] for [capacity]. Notify [email] in Teams when interactiveDelayThresholdPercentage crosses above 80, grouped by capacityId. Verify the subscription and running rule, and return the Activator link.
    ```

1. Follow the returned link to the Fabric portal. In the rule's **Definition** tab, verify that it monitors `interactiveDelayThresholdPercentage`, groups events by `capacityId`, and uses **Increases above** with a value of **80**. Confirm that the rule is running.

    :::image type="content" source="media/activator-trigger-driven-agents/capacity-rule.png" alt-text="Screenshot of a running capacity rule that monitors interactive delay threshold percentage and increases above 80." lightbox="media/activator-trigger-driven-agents/capacity-rule.png":::

    A threshold-crossing condition avoids repeated notifications on every event while the measure remains high. For more information, see [Create custom alerts on Fabric capacity overview events](../../real-time-hub/set-custom-alerts-fabric-capacity-overview-events.md).

### Subscribe to the capacity trigger

With the rule running, ask your local coding agent to subscribe to its activations:

```text
Subscribe to the capacity-pressure rule you just created and monitor new activations in the background.
When it fires, use the Fabric Capacity Metrics app to investigate why it fired. Has there been a recent increase in usage? Is a particular item consuming a lot of capacity? Suggest a list of next steps after the investigation is complete.
```

Confirm that the agent starts its background poller and identifies the rule it's monitoring. When the rule fires, check the rule's **History** tab for an activation, then confirm that the poller delivers that activation into your agent's session.

Give the agent access to the relevant capacity metrics so it can investigate the activation and recommend next steps.

## Scenario 2: Monitor real-time streams

In this scenario, you use Eventstream's built-in **Bicycles** sample data to respond to operational data. Activator alerts the agent when a bicycle station has no empty docks for one minute. The agent then investigates and recommends rebalancing options.

### Author the bicycle station rule

1. Give your coding agent the following prompt, specifying your workspace if it isn't already selected:

    ```text
    Using skills-for-fabric, create an Eventstream in my workspace using Microsoft Fabric's built-in Sample data -> Bicycles source. Connect it to an Activator and alert me when a station has no empty docks for one minute. Return the link to the Activator.
    ```

1. Follow the returned link and verify the rule's definition. Group readings by `BikepointID`, monitor `No_Empty_Docks`, and check that the value is less than **1** for **1 minute**. Confirm that the rule is started and that source events are arriving.

    :::image type="content" source="media/activator-trigger-driven-agents/bicycles-rule.png" alt-text="Screenshot of a bicycle station rule that monitors empty docks and detects a value below one for one minute." lightbox="media/activator-trigger-driven-agents/bicycles-rule.png":::

    Check your rule's running state and remove any station-specific filter unless you intend to monitor only that station.

### Subscribe to the bicycle station trigger

Ask your agent to subscribe to the trigger:

```text
Subscribe to the bike-availability alerts we just created. When a station has no empty docks, check whether the problem is persistent or recurring and compare bike and dock availability across other stations. Recommend which stations need operational attention first, and suggest rebalancing options, such as moving bikes from full stations to stations short of bikes, using recent readings and distances.
```

When an activation appears in the rule's **History** tab, confirm that a corresponding message reaches your agent session. Give the agent access to recent station readings and location data to compare stations and distances.

## Architecture

Activator monitors your data source around the clock. A background caller polls Activator for new activations and delivers them to your coding agent, which investigates and responds.

:::image type="content" source="media/activator-trigger-driven-agents/architecture.png" alt-text="Diagram of data sources flowing through Activator rules and activations to an MCP polling tool, a local background poller, and an AI agent." lightbox="media/activator-trigger-driven-agents/architecture.png":::

Activator handles continuous monitoring, so your local coding agent doesn't have to query each source for trigger conditions. The background caller uses the `poll_for_new_events` MCP tool to retrieve new activations and saves a continuation cursor for the next poll.

Use skills-for-fabric to author and start the Activator rules. For background polling, your coding agent uses the guidance in the `poll_for_new_events` tool description to write, install, and configure the caller. Your agent host runs the caller and provides the supported mechanism for delivering activations into your session. This setup doesn't require a separate skills-for-fabric polling skill.

## Clean up

When you're finished, stop the local background poller and the Activator rules. Delete any Activator and eventstream items that you created only for these scenarios. Don't delete a shared capacity or workspace.

## Related content

- [What is Fabric Activator?](activator-introduction.md)
- [Get started with the remote MCP server for Activator](../mcp-remote-activator.md)
- [Create custom alerts on Fabric capacity overview events](../../real-time-hub/set-custom-alerts-fabric-capacity-overview-events.md)
- [Add sample data to an eventstream](../event-streams/add-source-sample-data.md)
