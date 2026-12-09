---
title: Build a Fabric IQ declarative agent with Microsoft 365 Agents Toolkit
description: Learn how to build, test, and share a Microsoft 365 Copilot declarative agent that answers questions by using a curated set of Power BI reports and semantic models.
author: fabiovillatoroPM
ms.author: fvillatoro
ms.reviewer: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: how-to
ms.date: 11/16/2026
ai-usage: ai-assisted
---

# Build a Fabric IQ declarative agent with Microsoft 365 Agents Toolkit

Build a Fabric IQ declarative agent when you want a dedicated Microsoft 365 Copilot experience for a curated set of Power BI reports and semantic models. The agent can route questions to the right source, present tailored conversation starters, and follow business-specific response guidance.

This pro-code approach gives you direct control over the agent package and instructions. If you want a guided, no-code experience, use the [Fabric capability in Microsoft 365 Agent Builder](agent-builder-overview.md) instead.

Use this approach when you want to:

- Direct the agent to specific, trusted Power BI sources instead of searching broadly.
- Define how the agent chooses between sources with similar names or metrics.
- Provide conversation starters for common business questions.
- Add agent-level response or visualization guidance.
- Combine governed Fabric IQ analysis with other MCP or API actions to support broader business workflows.
- Package and distribute the agent through Microsoft 365.

The deployed agent uses the signed-in user's existing Power BI access. Sharing the agent doesn't grant access to reports, semantic models, or data.

:::image type="content" source="media/declarative-agent/fabric-iq-declarative-agent-architecture.png" alt-text="Architecture diagram showing an author using Visual Studio Code, Microsoft 365 Agents Toolkit, and Fabric IQ MCP at design time; packaging and deploying the declarative agent; and a signed-in user querying Power BI through the packaged Fabric IQ action with existing permissions, RLS, and OLS." lightbox="media/declarative-agent/fabric-iq-declarative-agent-architecture.png":::

## What you'll build

This article uses a **Sales Insights** agent as a reusable example. The agent:

- Answers questions from one or more approved Power BI reports or semantic models.
- Uses an item-routing table to select the right source.
- Offers conversation starters for common sales questions.
- Preserves relevant context in follow-up questions.
- Uses Code Interpreter for optional chart generation.

Replace the example names, item IDs, measures, dimensions, and prompts with values from your Power BI content.

## Prerequisites

Before you begin, ensure you have:

- A Microsoft 365 development environment that meets the [requirements for Copilot extensibility](/microsoft-365/copilot/extensibility/prerequisites).
- Permission to upload custom apps in your development tenant.
- A Microsoft 365 Copilot Premium license for each person who builds or uses the agent.
- A Microsoft Fabric tenant whose [home region](../../admin/find-fabric-home-region.md) supports all Fabric workloads, not a Power BI-only region. Check [Fabric regional availability](../../admin/region-availability.md#regional-fabric-and-power-bi-workload-availability).
- [Visual Studio Code](https://code.visualstudio.com/).
- [Microsoft 365 Agents Toolkit](https://aka.ms/M365AgentsToolkit) version 6.12.0 or later.
- Access to each Power BI report or semantic model that you plan to configure.
- The name, browser URL, or item ID for each Power BI source.
- The **Fabric data available in M365 Copilot** setting enabled for the intended users.
- For Fabric tenants outside the United States or European Union, the cross-geography Azure OpenAI processing tenant setting enabled.

## Plan the agent

Start with a narrow business purpose and a small set of trusted sources. A focused agent is easier to test and less likely to route a question to the wrong report or semantic model.

For each source, record:

| Detail | Example |
| --- | --- |
| Power BI source | Sales Performance |
| Item type | Report |
| Item ID | `<report-id>` |
| Use it for | Sales, orders, markets, and product performance |
| Important measures | `[Total Sales]`, `[Order Count]` |
| Important dimensions | Region, Product Category, Fiscal Period |

During planning, use the [Fabric IQ MCP server](fabric-iq-mcp.md) to find Power BI content, resolve item URLs, and inspect report and semantic model metadata. The MCP connection used by your authoring client is separate from the Fabric IQ action packaged with the finished declarative agent.

To resolve an item and inspect its contents with Fabric IQ MCP, give your MCP client the report or semantic model browser URL. Don't use a Power BI share link. Ask the client to return:

- The item name, type, and ID.
- The report pages and visuals, when the source is a report.
- The relevant measures, dimensions, relationships, and business descriptions.
- Any ambiguity that the agent instructions should resolve.

## Create the agent project

Create a basic declarative agent project with Microsoft 365 Agents Toolkit:

1. Open Visual Studio Code.
1. Select the **Microsoft 365 Agents Toolkit** icon in the Activity Bar.
1. Select **Create a New Agent/App**.
1. Select **Declarative Agent**.
1. Select **Add an Action**, and then select **Start with an MCP Server**.
1. Enter `https://api.fabric.microsoft.com/v1/mcp/fabricaihub/integrations/m365`.
1. For the authentication type, select **None**. Microsoft 365 Copilot handles the signed-in user's identity when the agent calls the Fabric IQ integration.
1. Choose a project folder.
1. Enter a name, such as `Sales Insights`.

Agents Toolkit creates the project and the files required to package, validate, and provision it. The main files that you customize in this article are:

```text
appPackage/
├── manifest.json
├── declarativeAgent.json
├── instruction.txt
├── ai-plugin.json
├── color.png
└── outline.png
```

Agents Toolkit also creates the project configuration and environment files. Keep those generated files in the project root.

## Configure the declarative agent

Replace the contents of `appPackage/declarativeAgent.json` with the following example:

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/copilot/declarative-agent/v1.9/schema.json",
  "version": "v1.9",
  "name": "Sales Insights",
  "description": "Answers sales and product performance questions by using curated Power BI content.",
  "instructions": "$[file('instruction.txt')]",
  "conversation_starters": [
    {
      "title": "Top markets",
      "text": "Which markets generated the most sales in the latest complete quarter?"
    },
    {
      "title": "Product performance",
      "text": "Which product categories are driving sales growth?"
    },
    {
      "title": "Sales trend",
      "text": "Show the monthly sales trend for the current fiscal year."
    }
  ],
  "capabilities": [
    {
      "name": "CodeInterpreter"
    }
  ],
  "actions": [
    {
      "id": "fabric-iq-action",
      "file": "ai-plugin.json"
    }
  ]
}
```

The example enables Code Interpreter so that the agent can generate charts and perform calculations when appropriate. Remove the `capabilities` property if your agent doesn't need it.

The declarative agent schema supports up to 12 conversation starters and up to 8,000 characters of instructions. Keep the starters specific to questions the configured Power BI sources can answer.

## Add the Fabric IQ action

The `actions` entry in `declarativeAgent.json` points to the plugin manifest that Agents Toolkit generated for the Fabric IQ MCP server.

Use [dynamic tool discovery](/microsoft-365/copilot/extensibility/plugin-dynamic-tool-discovery) instead of pinning Fabric IQ tool definitions in the agent package. With dynamic discovery, Microsoft 365 Copilot retrieves the current tool names, descriptions, and input schemas from the MCP server at runtime. Changes to the server's toolset don't require you to duplicate its schema or republish the agent.

Agents Toolkit enables dynamic discovery by default. In `appPackage/ai-plugin.json`, keep the top-level `functions` array empty, omit `mcp_tool_description`, and set `run_for_functions` to `["*"]`. Generated metadata such as the namespace, display name, description, and property order can differ based on your project and Agents Toolkit version. Don't replace those generated values just to match the example. Confirm that the manifest follows this dynamic-discovery pattern:

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/copilot/plugin/v2.4/schema.json",
  "schema_version": "v2.4",
  "namespace": "fabriciq",
  "name_for_human": "Fabric IQ",
  "description_for_human": "Answers questions grounded in curated Power BI reports and semantic models.",
  "description_for_model": "Ask questions about the Power BI items configured in the agent instructions. Pass the item ID from the routing table.",
  "functions": [],
  "runtimes": [
    {
      "type": "RemoteMCPServer",
      "auth": {
        "type": "None"
      },
      "spec": {
        "url": "https://api.fabric.microsoft.com/v1/mcp/fabricaihub/integrations/m365"
      },
      "run_for_functions": [
        "*"
      ]
    }
  ]
}
```

The Fabric IQ runtime is read-only. Microsoft 365 Copilot handles the signed-in user's identity when the agent calls the Fabric IQ integration.

## Write the agent instructions

Use the generated `appPackage/instruction.txt` file to define the agent's purpose, route questions to the right Power BI source, and control agent-level behavior.

Before you write the instructions, decide where each type of guidance belongs. Put model-specific definitions as close to the data as possible. If a rule should apply whenever a semantic model is used, add it through the Power BI **Prep data for AI** experience. Keep routing, agent purpose, cross-source behavior, and agent-only presentation preferences in the declarative agent instructions.

Start with the following template:

```markdown
# Purpose

Use Fabric IQ to answer sales and product performance questions from the approved Power BI sources in this file.

Don't invent values or answer a data question from general model knowledge. If the configured sources can't answer a question, explain the limitation.

# Source routing

Use the available Fabric IQ action with the selected item ID.

| Source | Type | Item ID | Use for |
| --- | --- | --- | --- |
| Sales Performance | Report | `<report-id>` | Sales, orders, markets, products, and fiscal-period trends |

Routing rules:

- Use **Sales Performance** for all sales and product performance questions.
- Ask the user to clarify when a metric, market, product, or time period is ambiguous.
- Keep the selected source, filters, and time period for follow-up questions unless the user changes them.

# Produce answers

- Lead with the main finding.
- State the measure, filters, and time period used.
- Cite the Power BI source returned by Fabric IQ.
- Distinguish a share of the total from a share within a filtered subset.
- Don't estimate missing values.
- Suggest up to three relevant follow-up questions.
```

Replace `<report-id>` with the resolved Power BI report ID. Add one row and a clear routing rule for each additional report or semantic model.

When multiple sources contain similar metrics, state which measure belongs to each source and when to ask for clarification. For example:

```markdown
- Use `[Gross Sales]` from **Sales Performance** for customer demand questions.
- Use `[Net Revenue]` from **Finance Summary** for recognized-revenue questions.
- If the user asks only for "revenue," ask which definition they want.
```

Don't instruct the agent to join multiple semantic models in one query. Fabric IQ runs each query against one semantic model. For a cross-source question, instruct the agent to query each source separately, explain how it aligned the results, and avoid comparisons when the grain or business definitions don't match.

## Add optional chart guidance

Only add chart rules when your audience needs a consistent presentation style. Fabric IQ and Microsoft 365 Copilot already provide default formatting and chart behavior.

If you enabled Code Interpreter, you can add guidance such as:

```markdown
# Charts

- Include a chart when it makes a comparison or trend easier to understand.
- Use a sorted horizontal bar chart for rankings and a line chart for trends.
- Use business-friendly axis titles instead of generic labels.
- Include units in labels and titles.
- Don't create a chart when the result contains fewer than three comparable values.
```

Test chart guidance with representative prompts. Remove rules that make responses slower or less readable.

Declarative agents can also use [built-in capabilities and custom actions](/microsoft-365/copilot/extensibility/build-declarative-agents-add-capabilities), such as image generation and additional MCP or API plugins. For example, an agent can analyze governed sales metrics with Fabric IQ, visualize the result with Code Interpreter, and then call a separately configured action to start an approved business workflow. Configure authentication and permissions independently for every additional action.

## Add icons

Replace the generated icons in `appPackage`:

- Use `color.png` for the 192 x 192 color icon.
- Use `outline.png` for the 32 x 32 outline icon.

Use original artwork that follows your organization's branding and Microsoft 365 app-package requirements.

## Package and validate the agent

From the project root, run:

```powershell
npx --yes @microsoft/m365agentstoolkit-cli package --env dev
npx --yes @microsoft/m365agentstoolkit-cli validate --env dev
npx --yes @microsoft/m365agentstoolkit-cli validate --env dev --package-file appPackage/build/appPackage.dev.zip
```

The package command creates `appPackage/build/appPackage.dev.zip`. The first validation command checks the source manifests. The second command validates the generated app package, including its packaged file references and icons.

Fix all validation errors before you provision the agent. If validation reports an unresolved file reference, confirm that `instruction.txt` and `ai-plugin.json` are in the same `appPackage` folder as `declarativeAgent.json`, and that the `instructions` property references the generated instruction filename.

## Provision and test the agent

Sign in to your Microsoft 365 development tenant in Agents Toolkit. Confirm that **Custom App Upload Enabled** and **Copilot Access Enabled** appear for your account.

Provision the agent from the Agents Toolkit **Lifecycle** pane, or run:

```powershell
npx --yes @microsoft/m365agentstoolkit-cli provision --env dev
```

Provisioning builds and validates the app package, updates the Teams app, runs responsible AI validation, and publishes the Microsoft 365 title. After provisioning succeeds, the output includes a share link that opens the agent in Microsoft 365 Copilot.

> [!TIP]
> If the `copilotAgent/publish` action fails with `New title must have a higher version than the existing title`, increase the `version` value in `appPackage/manifest.json`. For example, change `1.0.1` to `1.0.2`, save the file, and run the provision command again. Each update to an existing Microsoft 365 title requires a higher app version.

To test the agent:

1. Go to [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat).
1. Open the **Agents** list.
1. Select the development version of your agent.

    :::image type="content" source="media/declarative-agent/sales-insights-agent-list.png" alt-text="Screenshot of the Agents list in Microsoft 365 Copilot with the Sales Insights agent available." lightbox="media/declarative-agent/sales-insights-agent-list.png":::

1. Run each conversation starter.
1. Ask an ambiguous question and confirm that the agent requests clarification.
1. Ask a follow-up question and confirm that the source, filters, and time period carry forward correctly.
1. Confirm that responses include the expected Power BI citation.
1. Test with users who have different Power BI permissions or RLS assignments.

The configured name, description, icon, and conversation starters appear when you open the agent.

:::image type="content" source="media/declarative-agent/sales-insights-agent.png" alt-text="Screenshot of the Sales Insights agent open in Microsoft 365 Copilot with three sales conversation starters." lightbox="media/declarative-agent/sales-insights-agent.png":::

Check the following behavior before distribution:

- The agent chooses the intended Power BI source.
- Measures and business terms match the configured model.
- The response states relevant filters and time periods.
- Charts use the intended labels and units.
- The agent doesn't expose data the signed-in user can't access.
- The agent explains when its configured sources can't answer a question.

## Share or publish the agent

Keep the agent private while you test it. When testing is complete, use [Microsoft 365 Agents Toolkit publishing guidance](/microsoftteams/platform/toolkit/publish) to share the package with a limited audience or submit it to your organization's app catalog.

An administrator might need to approve the agent before it becomes available to your organization. Sharing or publishing the agent doesn't change Power BI permissions. Each user must have licensed access and permission to the Power BI content that answers their question.

## Permissions and data security

- **User identity:** The agent accesses Fabric IQ under the signed-in user's identity.
- **Power BI access:** Users can query only reports, semantic models, and data they can access.
- **RLS and OLS:** Power BI row-level security (RLS) and object-level security (OLS) continue to apply.
- **Read-only behavior:** The Fabric IQ action doesn't create, update, or delete Power BI content.
- **Agent sharing:** Access to the agent and access to its Power BI sources are managed separately.
- **Microsoft 365 access:** The **Fabric data available in M365 Copilot** setting controls whether intended users can receive Fabric answers. For more information, see [Use Power BI data in Microsoft 365 Copilot Chat](/microsoft-365/copilot/copilot-powerbi-copilot-chat).
- **Metadata sharing:** The **Share Fabric data with your Microsoft 365 services** setting affects proactive Power BI discovery. It isn't required when the agent routes directly to configured Power BI item IDs. For more information, see [Share data with your Microsoft 365 services](../../admin/admin-share-power-bi-metadata-microsoft-365-services.md).
- **Data processing:** Power BI data answering uses Azure OpenAI processing in the United States or European Union. For Fabric tenants outside these geographies, enable the cross-geography processing tenant setting. For more information, see [Copilot and Agent admin settings](../../admin/service-admin-portal-copilot.md#data-sent-to-azure-openai-can-be-processed-outside-your-capacitys-geographic-region-compliance-boundary-or-national-cloud-instance).

## Considerations and limitations

- The quality of the response depends on the model metadata, measures, relationships, descriptions, and data available to the signed-in user.
- Each Fabric IQ query targets one semantic model. Cross-source comparisons require separate queries and compatible business definitions.
- Power BI dashboards, paginated reports, and top-level Power BI apps aren't supported as query sources.
- Agent instructions are limited to 8,000 characters. Keep detailed model-specific guidance in Power BI when possible.
- Code Interpreter is optional. It can add latency when the agent generates a chart or performs an additional calculation.
- Agent responses can be incomplete or inaccurate. Verify important findings against the cited Power BI content.

## Related content

- [Use Fabric IQ in Microsoft 365 Agent Builder](agent-builder-overview.md)
- [Fabric IQ in Microsoft 365 Copilot Chat](microsoft-365-copilot-overview.md)
- [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md)
- [Create declarative agents by using Microsoft 365 Agents Toolkit and JSON](/microsoft-365/copilot/extensibility/build-declarative-agents)
- [Build a plugin for a declarative agent from an MCP server](/microsoft-365/copilot/extensibility/build-mcp-plugins)
- [Write effective instructions for declarative agents](/microsoft-365/copilot/extensibility/declarative-agent-instructions)
- [Publish your agent](/microsoft-365/copilot/extensibility/publish)
