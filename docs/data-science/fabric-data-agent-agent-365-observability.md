---
title: Understand Fabric data agent activity with Microsoft Agent 365
description: Understand agent identities, usage metrics, audit records, and trace correlation for Fabric data agent observability with Microsoft Agent 365.
author: mayurjain1208
ms.author: mayurjain
ms.service: fabric
ms.subservice: data-science
ms.topic: concept-article
ms.date: 12/07/2026
ms.collection: ce-skilling-ai-copilot
ai-usage: ai-generated
---

# Understand Fabric data agent activity with Microsoft Agent 365

When people use a Fabric data agent, you want to understand more than whether an answer appeared. You want to know which agent handled the interaction, how people are using it, and which tools it called along the way.

Fabric data agents send agent invocation and tool execution activity to Microsoft Agent 365. Agent 365 uses OpenTelemetry trace data to group related units of work, called *spans*, into a run. You can use the Microsoft 365 admin center to review usage, Microsoft Purview to inspect audit records, and Microsoft Defender to correlate invocations with tool executions. For the shared model, see [Agent 365 observability concepts](/microsoft-agent-365/developer/observability-concepts).

This article explains how identity, aggregate usage, audit records, and traces fit together. Use these concepts to connect an agent's registered identity to the activity it produces and understand the relationship between an interaction and the work performed within it.

## Where agent activity appears

Each experience answers a different question:

| Experience | What you use it for |
| --- | --- |
| Microsoft 365 admin center | Identify the registered agent and review usage trends. |
| Microsoft Entra | Understand the relationship between the agent identity and its identity blueprint. |
| Microsoft Purview Audit | Select an individual audited action and collect its correlation identifiers. |
| Microsoft Defender advanced hunting | Find related invocation and tool records in `CloudAppEvents`, and inspect their relationships. |

## Access and data collection

To follow an agent's activity across these experiences, you need its registered identity, observability collection enabled in Fabric, and permission to view the records in each service. The initial release supports newly created data agents. See [Limitations and data availability](#limitations-and-data-availability).

Check access separately for each experience. Opening a link from one portal doesn't grant permission in another.

| Requirement | What to check |
| --- | --- |
| Fabric tenant setting | A Fabric administrator must turn on **Enable sending observability data from Fabric agents to Agent 365**. Review the [tenant setting](#tenant-setting) and its data-handling implications before enabling collection. |
| Agent registry access | Use a role with read access to agent registry information, such as **AI Reader**. See [Agent management roles and permissions](/microsoft-agent-365/admin/agent-roles-perms). |
| Purview audit access | Auditing must be enabled. To search, you need the **Audit Logs** or **View-Only Audit Logs** role in Purview. See [Search the audit log](/purview/audit-search#before-you-search-the-audit-log). |
| Defender access and data | Your account needs advanced hunting access. `CloudAppEvents` requires Defender for Cloud Apps and collection of Microsoft 365 activities. See [Advanced hunting access](/defender-xdr/advanced-hunting-overview#get-access) and [CloudAppEvents prerequisites](/defender-xdr/advanced-hunting-cloudappevents-table#prerequisites). |
| Agent 365 licensing | At least one user in the tenant must have a Microsoft 365 E7 or Microsoft Agent 365 license assigned for Agent 365 observability ingestion. See [Agent 365 licensing guidance](/microsoft-agent-365/admin/agent-365-overview#licensing-for-agent-management) and [observability eligibility conditions](/microsoft-agent-365/developer/observability-concepts#limits-and-drop-conditions). |

A license available in the tenant but not assigned isn't sufficient for ingestion. You also need the licenses and roles required by Purview and Defender. Agent permissions to create identities or access data don't grant an administrator permission to read telemetry.

### Tenant setting

In Fabric, go to **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings**. Under **Microsoft Fabric**, turn on **Enable sending observability data from Fabric agents to Agent 365**. See the [Microsoft Fabric tenant settings index](../admin/tenant-settings-index.md#microsoft-fabric).

This setting allows Agent 365 to process and store observability data from supported Fabric agents, including operations agents and data agents. It applies to supported agents that are generally available or in preview.

Across supported Fabric agents, the setting allows data that can include the associated Fabric item, agent and user identifiers, user input and prompts, tool executions and agent responses, and LLM details. Activity identifiers, tool and model names, execution timestamps, completion status, and token usage can also be included. For the Fabric data agent invocation and tool execution fields, see [Records emitted by Fabric data agents](#records-emitted-by-fabric-data-agents).

> [!IMPORTANT]
> Observability data can include Customer Data and Personal Data. When this setting is on, data sent to Agent 365 can be processed or stored outside your capacity's geographic region, compliance boundary, or national cloud instance. Fabric data permissions don't carry over with observability data stored in Agent 365. Review the [Agent 365 observability concepts](/microsoft-agent-365/developer/observability-concepts) and [Agent 365 roles and permissions](/microsoft-agent-365/admin/agent-roles-perms) before enabling the setting.

## Understand the identifiers

A conversation, a run, and an individual event aren't interchangeable.

| Identifier | What it tells you |
| --- | --- |
| Agent identity | Which agent participated. Agent 365's documented `gen_ai.agent.id` uses the Entra application ID (`appId`), not the directory object ID. |
| Blueprint identity | Which blueprint the agent identity was created from. It isn't the individual agent's identity. |
| Conversation ID | Which logical conversation contains the interaction. Use it to find related activity, then use the trace to select the run. |
| Trace ID | Which spans belong to the same run. All spans in a run share a trace ID. |
| Span ID | Which individual unit of work a span represents, such as an agent invocation or a tool execution. |
| Parent span ID | Which span directly started the work. Matching a tool's parent span ID to an invocation's span ID establishes the parent-child relationship. |
| Event ID | Which individual audit record you're viewing. Match the payload's `Id` in Purview and Defender to identify the same audited action, not an entire conversation. |
| Session identifier | The session context in `SessionIdentity`. Use `TraceId` to select a run and `Id` to select an audit record. |

In Fabric data agent records, `TraceId` identifies the trace, `OpId` identifies the span, `ParentId` identifies its parent span, and `Id` identifies the audit event. These are properties of the event payload, not the top-level Defender `ReportId`.

The [attribute reference](/microsoft-agent-365/developer/observability-attribute-reference) documents fields such as `ConversationId`, `SessionIdentity`, and the operation-specific agent identity fields. The [span hierarchy guidance](/microsoft-agent-365/developer/direct-open-telemetry-integration#span-hierarchy-and-run-grouping) explains trace, span, and parent-span relationships.

## Records emitted by Fabric data agents

Fabric data agents emit agent invocation records (`InvokeAgent`) and tool execution records (`ExecuteToolBySDK`). An invocation record describes the agent run and its caller. A tool execution record describes an individual tool operation and carries the identifiers needed to connect it to its parent span.

In Defender advanced hunting, these properties are in `RawEventData`. The following table describes the fields in the invocation and tool execution records. For graph and ontology tool execution coverage, see [Limitations and data availability](#limitations-and-data-availability).

| Information | Invocation record | Tool execution record |
| --- | --- | --- |
| Audit envelope | `Id`, `RecordType`, `Operation`, `Workload`, `Version`, and `OrganizationId` identify the audit record, event category, and tenant context. | The same envelope fields identify the tool audit record. Each record has its own `Id`. |
| Timing | `CreationTime` and `CompletionTime` record the operation's start and completion timestamps. | The same fields describe the tool operation's timing. |
| Invoked or executing agent | `TargetAgentId`, `TargetAgentName`, and `TargetAgentBlueprintID` identify the invoked agent and its blueprint. | `AgentId`, `AgentName`, and `AgentBlueprintId` identify the agent executing the tool and its blueprint. |
| Caller | `UserId`, `UserKey`, and `UserType` provide caller context. `AgentId` and `AgentBlueprintId` describe a calling agent, not the invoked agent. | User fields don't identify the initiating person and can contain unavailable or placeholder values. Use the parent invocation to identify the human caller. |
| Correlation | `ConversationId`, `TraceId`, `OpId`, `ParentId`, and `SessionIdentity` identify the conversation, trace, span, parent span, and session. | The same fields connect the tool operation to its conversation and parent span. |
| Tool | Tool identity belongs to the tool execution record. | `ToolName` identifies the executed tool. |
| Source and platform | `ChannelName`, `InvokeSource`, and `PlatformTargetAgentType` describe the invocation's channel, source, and agent type. | `ChannelName`, `PlatformAgentType`, and `AgentPlatform` describe the tool operation's channel and agent platform. |
| Error details | `ErrorType` and `ErrorMessage` provide error information when populated. | `ErrorCode` and `ErrorMessage` provide error information when populated. |
| Additional context | `RequestId`, `ResponseId`, and `TargetAgentUserKey` can appear in the record. A field's presence doesn't mean it contains a value. | `RequestId` and `ResponseId` can appear in the record and can be empty. |

For human-initiated invocations, caller-agent identifiers can contain placeholder values because the caller isn't another agent. Use the `TargetAgent*` fields to identify the invoked data agent and the invocation's user fields to identify the caller.

The fields described here provide execution metadata, not a conversation transcript. `ToolName` identifies a tool; `ResponseId` identifies a response rather than containing response text. Agent 365 doesn't currently expose tool arguments and results as JSON properties in `CloudAppEvents.RawEventData`. See the [observability attribute reference](/microsoft-agent-365/developer/observability-attribute-reference#observability-attribute-table). A tool execution record therefore doesn't provide the tool's returned rows or generated file contents.

## Agent identity and blueprints

The agent registry is the starting point for understanding which agent produced activity. In the [Microsoft 365 admin center](https://admin.microsoft.com), **Agents** > **All agents** lists registered agents. Agent details provide management context, such as publisher information, and expose tabs according to the agent's capabilities.

For blueprint-derived agents, the blueprint supplies shared identity configuration; the individual agent identity identifies a particular agent created from it. Creating an Entra identity alone doesn't complete Agent 365 registration. See [Agent identity blueprints](/entra/agent-id/agent-blueprint) and [Agent 365 identity models](/microsoft-agent-365/developer/observability-concepts#identity-models).

Open the agent's details and locate its Microsoft Entra identity. Use the Entra application ID to match the registered agent to `TargetAgentId` on invocation records and `AgentId` on tool records. Use the blueprint's application ID for the corresponding blueprint fields. Directory object IDs aren't interchangeable with application IDs. See [Understand agent details](/microsoft-agent-365/admin/agent-details).

## Usage metrics and individual interactions

Usage metrics summarize adoption over a date range. Individual records explain what happened during a particular interaction. Use both views: an increase in sessions describes usage, while the related invocation and tool spans describe the work behind an interaction.

In the agent's details, open **Activity** to review **Active users** and **Sessions** over the selected date range. Use these trends to understand adoption, then open individual audit records to understand the activity behind an interaction. See [Agent activity](/microsoft-agent-365/admin/agent-details#agent-activity) for the admin-center experience.

An aggregate session count isn't a count of tool calls. One interaction can produce an invocation and multiple child tool executions. To correlate those individual records, use the conversation, trace, and span fields rather than the aggregate counts.

## Audit records and correlation

Microsoft Purview Audit provides records of individual audited actions. A record's operation describes the action, its agent and caller fields provide identity context, and its correlation identifiers connect it to related activity.

1. From the agent's activity experience, select **View agent activity** to open Purview. You can also open [Purview audit search](https://purview.microsoft.com/audit/auditsearch) directly.
1. Set the UTC date range to include the interaction. Under **Record Types**, select `AIInvokeAgent` and `AIExecuteTool`, then select **Search**.
1. After the search completes, open a record and use its agent identity fields to confirm that it belongs to the data agent.
1. Copy `ConversationId` and `TraceId` from the record. These identify the conversation and the run to query in Defender. Keep the payload's `Id` to locate the same audited action.
1. Follow [Query activity in Microsoft Defender](#query-activity-in-microsoft-defender) to find the invocation and tool records for that run.

Purview's keyword search covers indexed common-schema content, not every property in the audit payload. Use the record details to obtain the correlation fields. See [Find agent events in Microsoft Purview](/microsoft-agent-365/developer/microsoft-opentelemetry#find-agent-events-in-microsoft-purview) and [Search the audit log](/purview/audit-search).

## Query activity in Microsoft Defender

In [Microsoft Defender advanced hunting](https://security.microsoft.com/v2/advanced-hunting), `CloudAppEvents` contains agent activity records. `ActionType` identifies the kind of operation, and `RawEventData` contains the source event's properties.

The following illustrative KQL finds Fabric data agent invocation and tool records for a run and exposes their correlation fields. Replace the placeholders with `ConversationId` and `TraceId` from the same audit record, and adjust the one-day window to include the activity.

```kusto
let conversationIdToFind = "<conversation-id>";
let traceIdToFind = "<trace-id>";
CloudAppEvents
| where Timestamp > ago(1d)
| where ActionType in ("InvokeAgent", "ExecuteToolBySDK")
| extend Event = parse_json(tostring(RawEventData))
| where tostring(Event.ConversationId) == conversationIdToFind
| where tostring(Event.TraceId) == traceIdToFind
| project Timestamp, ActionType,
    ConversationId = tostring(Event.ConversationId),
    TraceId = tostring(Event.TraceId),
    SpanId = tostring(Event.OpId),
    ParentSpanId = tostring(Event.ParentId),
    AuditEventId = tostring(Event.Id),
    SessionIdentity = tostring(Event.SessionIdentity),
    TargetAgentId = tostring(Event.TargetAgentId),
    AgentId = tostring(Event.AgentId),
    ToolName = tostring(Event.ToolName),
    Event
| order by Timestamp asc
```

The action types and JSON parsing pattern follow the official [Defender advanced-hunting query](/microsoft-agent-365/developer/direct-open-telemetry-troubleshooting#defender-advanced-hunting-query). The conversation and identity fields follow the [attribute reference](/microsoft-agent-365/developer/observability-attribute-reference).

In the results, match a tool's `ParentSpanId` to the invocation's `SpanId` to find directly called tools. For nested work, follow each record's immediate parent rather than attaching every tool to the invocation. Compare `AuditEventId` with the Purview record's `Id` to locate the same audited action. The query preserves the full event payload for inspection; Defender's top-level `ReportId` isn't the audit payload's `Id`.

## Invocations and child spans

An invocation span represents an agent run. Tool spans represent individual tool executions within that run. Each span has its own span ID, and every span in the same run shares a trace ID. A child span's parent span ID points to the span that directly started its work.

For example, an invocation that directly calls two tools has the following conceptual structure:

```text
Agent invocation
  trace: <trace-id>
  span:  <invocation-span-id>
  |
  +-- Tool execution
  |     parent: <invocation-span-id>
  +-- Tool execution
        parent: <invocation-span-id>
```

Both tools share the invocation's trace and conversation, and each has a different span ID. The tree shows parentage, not execution order. Runs can have different numbers of tools or additional nested spans; don't assume every tool in a conversation is a direct child of the same invocation.

## Limitations and data availability

- **The initial release supports new data agents only.** Identity and Agent 365 observability are supported for all newly created Fabric data agents. Support for existing data agents is planned for the next update. Updating, sharing, or republishing an existing agent doesn't enable this support in the initial release.
- **Graph and ontology tools.** Tool execution attributes for graph and ontology within data agent aren't currently supported in Agent 365 observability.
- **Retention is specific to the service.** Agent 365 documents [30-day observability retention](/microsoft-agent-365/admin/data-residency-protection-compliance#data-retention). Native Defender advanced hunting queries [up to 30 days of raw data](/defender-xdr/advanced-hunting-overview#quotas-and-usage-parameters). Purview searchability depends on [licensing and audit retention policies](/purview/audit-search#before-you-search-the-audit-log). Don't assume a longer Purview retention period extends the Defender correlation window.

### If activity isn't visible

First, confirm that the data agent was created after support became available; existing data agents aren't supported in the initial release. Check that the Fabric tenant setting is enabled and the agent has an identity. Confirm the Agent 365 license assignment and your access to Purview and Defender. In Defender, verify that Microsoft 365 activity collection is enabled for `CloudAppEvents`, then check the query's UTC time range and copy both correlation identifiers from the same audit record. Activity outside the service's retention window won't appear in the query.

## Related content

- [Agent 365 observability concepts](/microsoft-agent-365/developer/observability-concepts)
- [Agent 365 observability attribute reference](/microsoft-agent-365/developer/observability-attribute-reference)
- [Understand agent details in Microsoft 365 admin center](/microsoft-agent-365/admin/agent-details)
- [Search the audit log](/purview/audit-search)
- [CloudAppEvents schema](/defender-xdr/advanced-hunting-cloudappevents-table)
