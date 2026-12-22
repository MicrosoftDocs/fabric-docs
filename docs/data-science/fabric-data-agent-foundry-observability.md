---
title: Observability for Fabric data agents in Microsoft Foundry (preview)
description: Learn how a Fabric data agent connected to a Foundry agent sends its logs and traces to the Application Insights resource attached to your Foundry project, how to read them, and how to control the telemetry with tenant settings.
author: amjafari
ms.author: amjafari
ms.reviewer: amjafari
ms.service: fabric
ms.subservice: data-science
ms.topic: concept-article
ms.date: 11/06/2026
ms.collection: ce-skilling-ai-copilot
ai-usage: ai-assisted
---

# Observability for Fabric data agents in Microsoft Foundry

When a Foundry agent calls a Fabric data agent as a tool, you can see what the data agent did to answer the request. The trace shows which data sources the data agent queried, how long each step took, and where a failure occurred. The Fabric tenant settings control what the data agent sends to the Application Insights resource connected to the Foundry project.

> [!IMPORTANT]
> This feature is in [preview](../fundamentals/preview.md).

This article covers calls made by a Foundry agent. To configure telemetry on the data agent in Fabric so you can monitor it wherever people use it, see [Monitor a Fabric data agent with Application Insights](data-agent-application-insights.md).

## Tenant settings

Two Fabric tenant settings control what the data agent sends when a Foundry agent calls it.

| Tenant setting | Default | What it allows |
| --- | --- | --- |
| **Fabric data agents can send operational metadata for observability in Application Insights** | On | Sends operational metadata, such as data agent display names, data source names, reasoning step IDs, and conversation IDs. |
| **Fabric data agents can also send user-level usage data for observability in Application Insights** | Off | Also sends user prompts and inputs, restated questions, data agent responses and outputs, generated queries, and underlying data. This data can contain customer content and personal data. |

The operational metadata setting must be on for the data agent to send telemetry. With the default settings, you can proceed with operational metadata only. To include user-level usage data, ask your Fabric administrator to turn on the second setting. For instructions, see [Check the tenant settings](data-agent-application-insights.md#check-the-tenant-settings).

> [!IMPORTANT]
> The Application Insights resource might be located outside your Fabric tenant's geographic region, compliance boundary, or national cloud instance. Review your organization's data residency and compliance requirements before sending telemetry, especially user-level usage data.

:::image type="content" source="media/data-agent-application-insights/fabric-admin-observability-tenant-settings.png" alt-text="Screenshot of the Fabric admin portal showing operational metadata enabled and user-level usage data disabled." lightbox="media/data-agent-application-insights/fabric-admin-observability-tenant-settings.png":::

## Set up tracing in Foundry

1. In your Foundry project, open **Agents**, select **Traces**, and select **Connect**. Create an Azure Monitor Application Insights resource or connect an existing one. Foundry turns on server-side tracing for the project when you connect the resource. For details, see [Connect Application Insights to your Foundry project](/azure/foundry/observability/how-to/trace-agent-setup#connect-application-insights-to-your-foundry-project).
1. In that project, [add a published Fabric data agent to a Foundry agent with Fabric IQ](data-agent-foundry-fabric-iq.md).
1. Run the Foundry agent with a question that uses the data agent. Open the Foundry agent's **Traces** tab to see the data agent's activity alongside the rest of the request. You can also query the telemetry in the connected Application Insights resource.

The Foundry portal shows traces from the last 90 days.

## Read the traces

Foundry Observability records each request as a trace. A trace consists of spans, and each span represents one unit of work with its own start time, duration, and status. Spans are nested, so reading a trace from top to bottom shows the path a request took and where the time was spent.

With only operational metadata enabled, you can see which data sources the Fabric data agent queried and the duration and status of each step. If your Fabric administrator also turns on [user-level usage data](#tenant-settings), the data agent can send prompts, responses, generated queries, and underlying data to the Foundry project's Application Insights resource.

The following example shows a Foundry agent that calls a Fabric data agent, which queries two data sources to answer the question:

```text
Request (trace)
└─ Foundry agent run
   └─ Fabric data agent (called as a tool)
      └─ Agent span            Overall run of the Fabric data agent
         ├─ Tool span          First data source the data agent queried
         └─ Tool span          Second data source the data agent queried
```

The following table shows who emits each part of the trace and examples of the metadata you can use to investigate a request.

| Level | Emitted by | Example metadata |
| --- | --- | --- |
| Foundry agent run | Foundry | Conversation ID, status, duration. |
| Fabric data agent (tool call) | Foundry | Data agent display name, status, duration. |
| Agent span | Fabric data agent | Data agent display name, conversation ID, status, duration. |
| Tool span | Fabric data agent | Data source name, reasoning step ID, status, duration. |

To investigate a slow response, compare span durations. For an unexpected answer, check the order of the data sources in the tool spans. For a failed request, check the span status to find where it failed.

## Who can see the logs and traces

Access to the data agent's telemetry depends on your permissions on the Application Insights resource that stores it.

| Where you view the data | Required access |
| --- | --- |
| Application Insights | A role with read permissions on the connected Application Insights resource, such as Monitoring Reader or Log Analytics Reader. |
| Microsoft Foundry project | Read permissions on the connected Application Insights resource and the Foundry User role or higher on the project. |

Access to a Foundry project alone doesn't grant access to telemetry.

If the underlying Log Analytics tables are [protected](/azure/azure-monitor/logs/protected-tables-configure), users also need the [Privileged Monitoring Data Reader](/azure/azure-monitor/logs/manage-access#privileged-monitoring-data-reader) role.

Fabric data permissions don't carry over to telemetry stored in Azure. If the data agent sends user-level usage data, people with the required telemetry permissions can see that data even if they can't open the data agent or its data sources in Fabric.

## Related content

- [Add Fabric data agents to a Foundry agent with Fabric IQ](data-agent-foundry-fabric-iq.md)
- [Set up tracing for AI agents in Microsoft Foundry](/azure/foundry/observability/how-to/trace-agent-setup)
- [Observability in generative AI](/azure/foundry/concepts/observability)
- [Configure Fabric data agent tenant settings](data-agent-tenant-settings.md)
