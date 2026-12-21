---
title: Monitor a Fabric data agent with Application Insights (preview)
description: Learn how to send telemetry from a Fabric data agent to Azure Monitor Application Insights, and how to view it in Application Insights or Microsoft Foundry.
author: amhjf
ms.author: amjafari
ms.service: fabric
ms.subservice: data-science
ms.topic: how-to
ms.date: 11/06/2026
ms.collection: ce-skilling-ai-copilot
ai-usage: ai-assisted
---

# Monitor a Fabric data agent with Application Insights (preview)

A Fabric data agent can send telemetry to an Azure Monitor Application Insights resource that you choose. Telemetry is the data that the data agent records about its own activity, such as the data sources it queried to answer a question. Application Insights is an Azure service that stores telemetry so that you can search and analyze it.

Use this telemetry to monitor your data agent's health, find problems, and understand how people use the data agent across applications and services. You can view the telemetry in Application Insights, or in a Microsoft Foundry project that's connected to the same Application Insights resource.

This article is for creators of Fabric data agents. It explains what your data agent sends, how to set it up, and who can view the data.

> [!IMPORTANT]
> This feature is in [preview](../fundamentals/preview.md).

## What the data agent sends

Two tenant settings control what a data agent can send. Fabric administrators manage tenant settings for the whole organization.

| Data | What it includes | Tenant setting | Default |
| --- | --- | --- | --- |
| Operational metadata | Data agent display names, data source names, reasoning step IDs, and conversation IDs. | **Fabric data agents can send operational metadata for observability in Application Insights** | On |
| User-level usage data, also called trace data | User prompts and inputs, restated questions, data agent responses and outputs, generated queries, and underlying data. This data can contain customer content and personal data. | **Fabric data agents can also send user-level usage data for observability in Application Insights** | Off |

The user-level usage data setting requires the operational metadata setting to be on.

Fabric can send telemetry for both draft and published runs.

> [!NOTE]
> Consumption channels such as Microsoft Foundry, Chat in Microsoft Copilot, and Microsoft Copilot Studio use the published version of the data agent.

The telemetry is stored in your Application Insights resource, so its retention and billing follow the settings of that resource and its Log Analytics workspace.

The same tenant settings apply when a Foundry agent calls your data agent as a tool. For those calls, the data agent sends telemetry to the Application Insights resource connected to the Foundry project. For more information, see [Observability for Fabric data agents in Microsoft Foundry](fabric-data-agent-foundry-observability.md).

## Prerequisites

- An existing Azure Monitor Application Insights resource, or an Azure subscription and permission to create one.
- Write permission on the data agent to add the connection. You have this permission if you can edit the data agent, for example through your workspace role or the **Edit and view details** sharing permission. For more information, see [Fabric data agent sharing and permission management](data-agent-sharing.md).
- To view the telemetry, read permissions on the Application Insights resource. For more information, see [Who can view the telemetry](#who-can-view-the-telemetry).
- To view the telemetry in Foundry, a [Foundry project](/azure/foundry/how-to/create-projects) and the Foundry User role or higher on that project.

## Limitations

These limitations apply to the Application Insights connection you configure in the data agent's settings.

- **Authentication:** The connection uses the instrumentation key to send traces. It doesn't support [Microsoft Entra authentication](/azure/azure-monitor/app/azure-ad-authentication). If local authentication is disabled on the Application Insights resource, the data agent can't export traces to it.
- **Workspace outbound access protection:** If [workspace outbound access protection](../security/workspace-outbound-access-protection-overview.md) is enabled for the data agent's workspace, you can't add the connection in the data agent's settings. This limitation applies even if a data connection rule allows the connection.

## Set up observability

Check your tenant settings, set up an Application Insights resource in Azure, and create a Fabric connection to that resource. Then select the connection in your data agent's settings.

### Check the tenant settings

Only a Fabric administrator can change tenant settings. If you aren't an administrator, ask your administrator to complete these steps:

1. Go to **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings**. If **Govern** isn't available in your region, go to **Settings** > **Admin portal** > **Tenant settings** instead. For details, see [How to get to the tenant settings](../admin/about-tenant-settings.md#how-to-get-to-the-tenant-settings).
1. Make sure that **Fabric data agents can send operational metadata for observability in Application Insights** is on. It's on by default.
1. To also send user-level usage data, turn on **Fabric data agents can also send user-level usage data for observability in Application Insights**.
1. Select **Apply** after each change.

Changes to tenant settings can take up to one hour to take effect.

> [!IMPORTANT]
> The Application Insights resource that stores the telemetry might be located outside your Fabric tenant's geographic region, compliance boundary, or national cloud instance. Review your organization's data residency and compliance requirements before you turn on these settings, especially user-level usage data.

![Screenshot of the Fabric admin portal showing operational metadata enabled and user-level usage data disabled.](media/data-agent-application-insights/fabric-admin-observability-tenant-settings.png)

### Create an Application Insights resource in Azure

1. In the Azure portal, [create an Application Insights resource](/azure/azure-monitor/app/create-workspace-resource?tabs=portal%2Cportal-2#create-an-application-insights-resource). If you already have a resource you want to use, open it instead.
1. On the resource's **Overview** page, under **Essentials**, copy the **Connection string**. You use the individual values from this string to create the Fabric connection.

### Create a connection to Application Insights

Any Fabric user can create a cloud connection to the Application Insights resource.

1. In Fabric, select the **Settings** icon in the header, and then select **Manage connections and gateways**.
1. On the **Connections** tab, select **New**.
1. In **New connection**, select **Cloud** and enter a **Connection name**. For **Connection type**, select **Azure Application Insights**.
1. Fill in the following fields using the connection string from Azure. For each field, copy only the value after `=` and before the next semicolon, if present.

    | Fabric field | Connection string key |
    | --- | --- |
    | **Ingestion Endpoint** | `IngestionEndpoint` |
    | **Live Endpoint** | `LiveEndpoint` |
    | **Application ID** | `ApplicationId` |

1. For **Authentication method**, select **Azure Application Insights**. In the **Azure Application Insights** field, enter the `InstrumentationKey` value from the same connection string.

    [![Screenshot of the Azure Application Insights cloud connection form, showing endpoint, application ID, and instrumentation key fields.](media/data-agent-application-insights/application-insights-connection.png)](media/data-agent-application-insights/application-insights-connection.png#lightbox)

1. Select **Create**.

Fabric uses the instrumentation key to send telemetry. Users who run the data agent don't need write permission on the Application Insights resource.

For more information about connections, see [Data source management](../data-factory/data-source-management.md).

### Turn on observability for your data agent

Before you turn on **Send usage data**, check that the operational metadata tenant setting is on. If it's off, ask your Fabric administrator to turn it on. When you turn on the toggle, Fabric sends operational metadata. If the user-level usage data tenant setting is also on, Fabric automatically includes user-level usage data, such as prompts and responses. You don't need to select it separately on the data agent.

1. Open your data agent in Fabric. In **Settings**, select **Agent observability**.
1. Turn on **Send usage data**.
1. Under **Connection to Application Insights**, select the connection you created from the **Application Insights connection** list.

    [![Screenshot of the Retail Demand and Inventory Agent settings, with Agent observability selected in the left pane and the Application Insights connection list visible.](media/data-agent-application-insights/agent-observability-settings.png)](media/data-agent-application-insights/agent-observability-settings.png#lightbox)

1. Select **Save connection**.

Saving the connection updates only the draft. If the data agent is already published, publish it again so calls to the published endpoint use the saved connection.

## View the telemetry in Application Insights

Data agent trace records appear in the `dependencies` table. New entries can take a few minutes to appear.

1. In the [Azure portal](https://portal.azure.com), open the Application Insights resource that you connected to the data agent.
1. Select **Logs**.
1. In **KQL mode**, run the following query. It shows up to 50 of the newest records in the selected time range.

    ```kusto
    dependencies
    | top 50 by timestamp desc
    ```

1. Expand a row to see its details. If other applications use the same resource, their records can also appear in the results.

## View the telemetry in Microsoft Foundry

To see your data agent's telemetry in Foundry, register the data agent in your Foundry project as an external agent. An external agent runs outside Foundry. Foundry stores only the registration and uses it to match telemetry to your data agent. It doesn't host or run the data agent.

1. Ensure that your Foundry project is connected to the same Application Insights resource that your data agent sends telemetry to. To connect a resource, see [Connect Application Insights to your Foundry project](/azure/foundry/observability/how-to/trace-agent-setup#connect-application-insights-to-your-foundry-project).
1. Copy your data agent ID. To find it, open the data agent in Fabric and look at the URL in your browser's address bar. The data agent ID follows `/aiskills/`, as in `.../groups/<workspace-id>/aiskills/<data-agent-id>`.
1. In the [Foundry portal](https://ai.azure.com), open your project, and then select **Build** > **Agents** > **New agent**.
1. Select **Link external agent**.

    :::image type="content" source="media/data-agent-application-insights/foundry-link-external-agent-menu.png" alt-text="Screenshot of the New agent menu in Microsoft Foundry showing the Link external agent option." lightbox="media/data-agent-application-insights/foundry-link-external-agent-menu.png":::

1. Enter a name and a description for the registration. For the OpenTelemetry ID, paste your data agent ID, and then select **Register**.

    :::image type="content" source="media/data-agent-application-insights/foundry-register-external-agent-dialog.png" alt-text="Screenshot of the Register external agent dialog in Microsoft Foundry showing the OTel agent ID field and Register button." lightbox="media/data-agent-application-insights/foundry-register-external-agent-dialog.png":::

To see the telemetry, go to **Build** > **Agents**, select your registered data agent, and then select the **Traces** tab.

Foundry matches telemetry to the registration by the OpenTelemetry ID. If the ID doesn't match your data agent ID, the telemetry doesn't appear in Foundry. It's still stored in Application Insights.

For more information, see [Register external agents for observability and evaluation](/azure/foundry/agents/how-to/register-external-agent).

## Who can view the telemetry

Azure permissions control access to the telemetry stored in Application Insights.

| Where you view the telemetry | Required access |
| --- | --- |
| Application Insights | A role with read permissions on the Application Insights resource, such as [Monitoring Reader](/azure/role-based-access-control/built-in-roles/monitor#monitoring-reader) or [Log Analytics Reader](/azure/azure-monitor/logs/manage-access#log-analytics-reader) |
| Microsoft Foundry | Read permissions on the Application Insights resource, plus the Foundry User role or higher on the Foundry project |

If the underlying Log Analytics tables are [protected](/azure/azure-monitor/logs/protected-tables-configure), users also need the [Privileged Monitoring Data Reader](/azure/azure-monitor/logs/manage-access#privileged-monitoring-data-reader) role. Access to a Foundry project alone doesn't include access to the telemetry.

Fabric permissions don't carry over to the telemetry. Anyone with read permissions on the Application Insights resource can view it, including user-level usage data, even if they can't open the data agent or its data sources in Fabric. Give read access only to people who should see this data.

## Troubleshooting

### No telemetry appears in Application Insights

Check that:

- The operational metadata tenant setting is on, as described in [Check the tenant settings](#check-the-tenant-settings). Changes can take up to one hour to take effect.
- **Send usage data** is on and the data agent is connected to the Application Insights resource you're checking.
- If you're using the published version, you published the data agent after saving the connection.
- Someone used the data agent after you turned on observability. New telemetry can take a few minutes to appear.

### User prompts and responses don't appear

Check that **Send usage data** is on for the data agent. Ask your Fabric administrator to confirm that both [tenant settings](#check-the-tenant-settings) are on. The user-level usage data setting is off by default.

### Telemetry doesn't appear in Foundry

Check that:

- Your Foundry project is connected to the same Application Insights resource that your data agent sends telemetry to.
- The OpenTelemetry ID in the registration matches your data agent ID.
- You have read permissions on the Application Insights resource.

## Related content

- [Observability for Fabric data agents in Microsoft Foundry](fabric-data-agent-foundry-observability.md)
- [Configure Fabric data agent tenant settings](data-agent-tenant-settings.md)
- [Get started with log queries in Azure Monitor Logs](/azure/azure-monitor/logs/get-started-queries)
- [Register external agents for observability and evaluation](/azure/foundry/agents/how-to/register-external-agent)
- [Data source management](../data-factory/data-source-management.md)
