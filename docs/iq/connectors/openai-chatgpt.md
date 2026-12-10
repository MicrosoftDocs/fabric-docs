---
title: Connect ChatGPT to Fabric IQ
description: Learn how to connect ChatGPT to Fabric IQ and ask questions about Power BI reports and semantic models.
author: fabiovillatoroPM
ms.author: fvillatoro
ms.reviewer: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: how-to
ms.date: 11/23/2026
ai-usage: ai-assisted
---

# Connect ChatGPT to Fabric IQ

Microsoft Fabric IQ connects ChatGPT to Power BI reports and semantic models through the Fabric IQ remote Model Context Protocol (MCP) server. You can ask questions in natural language, and ChatGPT can use the Fabric IQ skill and MCP tools to find Power BI content, inspect metadata, locate values, generate and run DAX queries, and explain the results.

> [!NOTE]
> The Microsoft Fabric IQ plugin for ChatGPT is currently in public preview. It's available to all ChatGPT account plans, including noncommercial plans. You still need a Microsoft Entra work or school account and the required access and license for the Power BI content that you query.

The Microsoft Fabric IQ plugin for ChatGPT packages:

- The Fabric IQ skill, which guides ChatGPT through the recommended discovery and query workflow.
- The Fabric IQ MCP connection, which provides the authenticated tools used by the skill.

Fabric IQ MCP is read-only and uses the signed-in user's existing Power BI and Fabric permissions. Connecting ChatGPT doesn't grant access to content or data that the user can't otherwise access. Power BI row-level security (RLS) and object-level security (OLS) continue to apply.

## Choose a ChatGPT setup

| Setup | When to use it |
| --- | --- |
| Microsoft Fabric IQ plugin | Recommended for ChatGPT web and desktop. Add the published plugin and connect your Microsoft Entra account. |
| Custom MCP server | Use when your organization requires a customer-managed Microsoft Entra application and MCP server configuration. |

Codex uses a separate installation and validation flow and isn't covered by this article.

## Prerequisites

Before you connect, ensure you have:

- A Microsoft Fabric tenant whose [home region](../../admin/find-fabric-home-region.md) supports all Fabric workloads, not a Power BI-only region. Check [Fabric regional availability](../../admin/region-availability.md#regional-fabric-and-power-bi-workload-availability).
- A Microsoft Entra work or school account.
- Access to at least one Power BI report or semantic model.
- Access to the ChatGPT plugin directory and permission from your workspace to install plugins or add custom MCP servers.
- Optional: A Microsoft Entra application registration if your organization requires the [customer-managed custom MCP server setup](fabric-iq-mcp.md).

In a managed ChatGPT workspace, Microsoft Fabric IQ plugin availability depends on the user's ChatGPT workspace role, the ChatGPT workspace's region and settings, and plugin support in the ChatGPT client.

In ChatGPT Business and Enterprise workspaces, workspace owners and administrators manage plugin availability under **Workspace settings** > **Plugins** and manage the plugin's underlying app access under **Workspace settings** > **Apps**.

## Install from the ChatGPT plugin directory

Open [Microsoft Fabric IQ in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af21ca839748191acb7732eff1e8a63) to go directly to the plugin installation page. Alternatively, find the plugin from ChatGPT:

1. In ChatGPT, open **Customize**, and then select **Plugins**.
1. Search for **Microsoft Fabric IQ**.

   :::image type="content" source="media/openai-chatgpt/find-fabric-iq-plugin.png" alt-text="Screenshot of the ChatGPT plugin directory search results showing the Microsoft Fabric IQ plugin." lightbox="media/openai-chatgpt/find-fabric-iq-plugin.png":::

1. Select the plus sign to add the plugin.
1. Open **Microsoft Fabric IQ**, and then select **Try in Chat**.

   :::image type="content" source="media/openai-chatgpt/open-fabric-iq-plugin.png" alt-text="Screenshot of the Microsoft Fabric IQ plugin page in ChatGPT with the Try in Chat option." lightbox="media/openai-chatgpt/open-fabric-iq-plugin.png":::

1. Sign in with your Microsoft Entra work or school account when prompted. If you see **Admin approval required**, see [Grant Microsoft Entra admin consent](#grant-microsoft-entra-admin-consent).
1. Review and accept the requested delegated permissions if prompted.

The published plugin includes the Fabric IQ skill, MCP connection configuration, and preregistered OAuth client configuration. You don't need to manually enter the MCP server URL or register an application for the native directory experience.

## Add a custom MCP server in ChatGPT

As an optional alternative to directory installation, an organization can connect Fabric IQ by using its own multitenant Microsoft Entra application and a custom MCP server. For general endpoint, authentication, and client configuration guidance, see [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md).

### Register a Microsoft Entra application

A tenant administrator completes this setup once:

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **App registrations**, and then select **New registration**.
1. Enter a name for the application.
1. For **Supported account types**, select **Accounts in any organizational directory**.
1. Add the web redirect URI that ChatGPT displays when you add the custom MCP server.
1. Under **API permissions**, add the delegated Power BI Service permissions `Item.Read.All` and `Item.Execute.All`. The connection also requests `offline_access`.
1. Under **Certificates & secrets**, create a client secret.
1. If your tenant blocks user consent, grant tenant-wide administrator consent.

> [!IMPORTANT]
> Don't add the client secret to a plugin package, source repository, or documentation screenshot.

### Add and connect the server

Each user completes these steps:

1. In ChatGPT, open **Plugins**.
1. Select **Add custom MCP server**.
1. Enter **Microsoft Fabric IQ** as the name.
1. Enter the following MCP server URL:

   ```text
   https://api.fabric.microsoft.com/v1/mcp/fabriciq
   ```

   > [!IMPORTANT]
   > ChatGPT custom MCP servers connect from OpenAI's hosted environment, so this setup requires public access to Fabric. If [**Block Public Internet Access**](../../security/security-private-links-overview.md#understand-private-endpoint-configuration) is enabled, ChatGPT can't reach Fabric through your private endpoint. Changing the server URL alone doesn't provide private-network access, so this setup doesn't support private-only tenants.

1. Select **OAuth**, and then enter the application (client) ID and client secret from the Microsoft Entra application.
1. Select **Connect**.
1. Sign in with your Microsoft Entra work or school account. If you see **Admin approval required**, see [Grant Microsoft Entra admin consent](#grant-microsoft-entra-admin-consent).
1. Enable Microsoft Fabric IQ in a new conversation.

On ChatGPT Business and Enterprise workspaces, an administrator might need to enable custom MCP servers or developer mode before members can add the connection.

## Verify the connection

Ask a question about a report or semantic model that you can access. If multiple sources might contain the requested data, include the report or semantic model name. For example:

```text
What was the scrap rate per plant in the last 30 days? Compare weekly trends for all plants for the last year.
```

A successful result verifies:

- Microsoft Entra authentication.
- Fabric IQ tool discovery and execution.
- The signed-in user's access to the report or semantic model.

ChatGPT can combine Fabric IQ tools to inspect the report and semantic model, generate a DAX query, execute it, and explain the returned result.

:::image type="content" source="media/openai-chatgpt/manufacturing-analysis.png" alt-text="Screenshot of a Fabric IQ response in ChatGPT showing scrap rates by plant and a weekly trend chart." lightbox="media/openai-chatgpt/manufacturing-analysis.png":::

### Explore advanced scenarios

After Fabric IQ returns grounded data, ask ChatGPT to analyze or present the results for your audience. For example:

```text
Build an interactive dashboard to analyze performance by various attributes, with the goal of identifying trends, health, and opportunities to improve.
```

:::image type="content" source="media/openai-chatgpt/interactive-manufacturing-dashboard.png" alt-text="Screenshot of an interactive plant health dashboard that ChatGPT created from manufacturing data returned through Fabric IQ." lightbox="media/openai-chatgpt/interactive-manufacturing-dashboard.png":::

Other scenarios include writing an executive report with charts, assessing whether manufacturing plants meet Six Sigma standards, identifying line-level quality opportunities, and proposing an improvement strategy. Verify important findings against the cited Power BI content before you share or act on them.

## Grant Microsoft Entra admin consent

By default, the `Item.Read.All` and `Item.Execute.All` delegated permissions don't require administrator consent. Users can consent when tenant settings allow it.

If your tenant blocks user consent, sign-in shows **Admin approval required**. An administrator with permission to grant tenant-wide consent, such as a Cloud Application Administrator, can review and approve the application. This Entra approval is separate from making the plugin available in a ChatGPT workspace.

The published Microsoft Fabric IQ plugin uses this preregistered application:

| Setting | Value |
| --- | --- |
| Enterprise application name | `ChatGPT` |
| Application (client) ID | `e0476654-c1d5-430b-ab80-70cbd947616a` |

Review the application identity and **all** permissions shown in the consent prompt before approving. The `ChatGPT` client application is also used for other ChatGPT integrations, so its consent and user-assignment settings aren't specific to Fabric IQ. Fabric IQ requires the delegated Power BI Service permissions `Item.Read.All` and `Item.Execute.All`; the sign-in flow also requests `offline_access`.

### Approve during sign-in

1. Start the Microsoft Fabric IQ plugin connection in ChatGPT and sign in with an Entra account authorized to grant consent in the intended tenant.
1. Confirm that the application is `ChatGPT` with the client ID shown in the table. Review the requested permissions.
1. If your organization approves the request, select the option to consent on behalf of your organization, and then accept.
1. Have each user connect with their own work or school account. Don't share the administrator's connected account.

### Approve without a ChatGPT account

An authorized administrator can grant consent without signing in to ChatGPT:

1. Replace `{your-tenant-id}` with the ID of the tenant whose users connect, and then open this URL:

   ```text
   https://login.microsoftonline.com/{your-tenant-id}/adminconsent?client_id=e0476654-c1d5-430b-ab80-70cbd947616a
   ```

1. Sign in with an account authorized to grant consent for that tenant. Verify the application identity and all requested permissions before selecting **Accept**.
1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID** > **Enterprise apps** > **All applications**. Find `ChatGPT` by its client ID, open **Permissions**, and verify the tenant-wide grant.

If the enterprise application already exists in your tenant, you can instead open **Permissions** and select **Grant admin consent**. See [Grant tenant-wide admin consent to an application](/entra/identity/enterprise-apps/grant-admin-consent).

Tenant-wide consent lets users sign in through the application; it doesn't grant access to Power BI reports, semantic models, or data beyond each user's existing permissions. Administrators can require [user assignment](/entra/identity/enterprise-apps/assign-user-or-group-access-portal) on the enterprise application to restrict who can sign in. Because this is a shared `ChatGPT` application, review the effect on other integrations before changing its assignments.

For a **custom MCP server**, use the client ID of the application your organization registered, **not** the published plugin's ID. If consent is required, grant it for that application by using the same Entra process.

## Troubleshoot the connection

| Symptom | What to do |
| --- | --- |
| **Admin approval required** appears during sign-in. | Ask a Microsoft Entra administrator to [review and approve the correct application](#grant-microsoft-entra-admin-consent). The published plugin and a custom MCP server can use different client IDs. |
| Sign-in is blocked after consent. | Ask your administrator to check enterprise application assignments, Conditional Access requirements, and Microsoft Entra sign-in logs for the account and tenant. |
| The connection stops working after it was connected. | Disconnect and reconnect Microsoft Fabric IQ, and then complete sign-in again. |
| The Microsoft sign-in flow doesn't start. | For a custom server, verify the endpoint, application ID, redirect URI, client secret, and OAuth selection. |
| Fabric IQ tools don't appear. | Reconnect Microsoft Fabric IQ and confirm that it is enabled in the conversation. |
| A report or semantic model isn't found. | Confirm that the signed-in user has at least read access to it, and use a more specific name or supported browser URL. |
| Answers omit rows or columns. | RLS or OLS might restrict the data available to the signed-in user. |
| A query returns a permission error. | Confirm access to the report or semantic model and the required delegated permissions. |

## Data and privacy

The plugin contains no credentials and stores no Fabric data. Questions and query results pass between ChatGPT and Microsoft Fabric as needed to answer the user's request.

Fabric IQ MCP reads data and runs queries on behalf of the signed-in user. It doesn't create, change, or delete reports, semantic models, or measures.

For more information, see the [Microsoft Privacy Statement](https://go.microsoft.com/fwlink/?LinkId=521839).

## Limitations and considerations

For current service limitations, see [Fabric IQ MCP limitations and considerations](fabric-iq-mcp.md#limitations-and-considerations). The following considerations are specific to ChatGPT:

- ChatGPT provides the conversational reasoning and response. Fabric IQ MCP provides authenticated Power BI discovery, metadata, value-search, and DAX execution tools.
- OpenAI licensing, client hosting, and model usage are separate from Fabric IQ MCP and Microsoft Fabric licensing.
- Codex has a separate setup flow and isn't proof that the ChatGPT directory listing is available.

## Related content

- [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md)
- [Fabric IQ MCP tool contract and limitations](fabric-iq-mcp.md#tool-contract)
- [Microsoft Fabric IQ third-party plugin repository](https://github.com/microsoft/fabriciq-thirdparty-plugins)
- [Model Context Protocol specification](https://modelcontextprotocol.io/)
