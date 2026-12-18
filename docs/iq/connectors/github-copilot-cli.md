---
title: Set up GitHub Copilot CLI for Fabric IQ
description: Install and sign in to GitHub Copilot CLI, connect the Fabric IQ MCP server, and install the Fabric IQ skill.
author: fabiovillatoroPM
ms.author: fvillatoro
ms.reviewer: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: how-to
ms.date: 12/14/2026
ai-usage: ai-assisted
---

# Set up GitHub Copilot CLI for Fabric IQ

Use GitHub Copilot CLI with the Fabric IQ MCP server to explore Power BI reports and semantic models from your terminal. The MCP server connects the CLI to your Fabric data; the optional Fabric IQ skill guides how the agent uses those tools. This setup also prepares the CLI to run Fabric IQ evaluations.

## Prerequisites

- Access to GitHub Copilot CLI through a supported subscription or organizational entitlement. If your organization manages Copilot access, it must allow GitHub Copilot CLI.
- A Microsoft Entra work or school account with access to at least one Power BI report or semantic model in a tenant that supports Fabric IQ MCP.
- An internet connection to install the CLI and the Skills for Fabric plugin, and network access to the Fabric IQ MCP endpoint.

Signing in to GitHub Copilot CLI and signing in to Fabric IQ MCP are **separate steps**. The first step enables the CLI's AI experience; the second step authorizes Fabric IQ to access Power BI content as your Microsoft Entra account. For supported content, permissions, and service limitations, see [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md).

## Install and sign in to GitHub Copilot CLI

Install the CLI by using one command for your platform:

| Platform | Command |
| --- | --- |
| Windows with WinGet | `winget install GitHub.Copilot` |
| macOS or Linux with Homebrew | `brew install --cask copilot-cli` |
| Any platform with Node.js 22 or later | `npm install -g @github/copilot` |

These are GitHub's installation commands. For other installation methods and current platform requirements, see [Install GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli).

If GitHub Copilot CLI is already installed, skip the installation command. Run `copilot --version` in your terminal to confirm that it's available. Otherwise, close and reopen your terminal after installation. Start the CLI:

```text
copilot
```

If you're not signed in, enter `/login` in the CLI and follow the prompts to authorize your account. For this walkthrough, use a GitHub account with Copilot access. On Windows or macOS, you can instead select your organization for CLI sign-in if you have eligible Microsoft Entra access and that option is available. Return to the CLI after authentication completes.

## Connect the Fabric IQ MCP server

GitHub Copilot CLI reads user-level MCP configuration from your **home directory**, not its installation directory or your project folder. On Windows, the file is `%USERPROFILE%\.copilot\mcp-config.json`. For example, `%USERPROFILE%` might be `C:\Users\<your-user-name>`. In PowerShell, find the full path for your account with:

```powershell
Join-Path $HOME '.copilot\mcp-config.json'
```

On macOS and Linux, the file is `~/.copilot/mcp-config.json`, where `~` means your home directory. If you set `COPILOT_HOME`, use `mcp-config.json` in that directory instead. Create the `.copilot` folder and the file if they don't exist. If you already have MCP servers configured, add the `FabricIQ` entry inside the existing `mcpServers` object instead of replacing the file.

```json
{
  "mcpServers": {
    "FabricIQ": {
      "type": "http",
      "url": "https://fabriciq.svc.cloud.microsoft/v1/mcp/fabriciq",
      "tools": ["*"]
    }
  }
}
```

If your organization uses private links, use `https://api.fabric.microsoft.com/v1/mcp/fabriciq` as the URL instead. For more about endpoint choices, client requirements, delegated authentication, and connection tests, see [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md).

Don't put an `Authorization` bearer token in this configuration. GitHub Copilot CLI uses its preregistered Microsoft Entra application for interactive OAuth, so you don't need to register another application for this client. When prompted, sign in with your Microsoft Entra work or school account and review the requested delegated Power BI Service permissions, `Item.Read.All` and `Item.Execute.All`. Tenant consent policies can require administrator approval. For other client scenarios and consent details, see [Authenticate](fabric-iq-mcp.md#authenticate).

## Install the Fabric IQ skill

The [Fabric IQ skill](../../fundamentals/skills-for-fabric-overview.md) is recommended but isn't required to connect the MCP server. It helps the agent select and combine Fabric IQ tools when answering questions about your reports or semantic models.

In GitHub Copilot CLI, add the Skills for Fabric marketplace and install the Fabric collection:

```text
/plugin marketplace add microsoft/skills-for-fabric
/plugin install fabric-skills@fabric-collection
```

Quit and restart the CLI to load the installed skills. Enter `/skills` to confirm that the Fabric IQ skill is available. You don't need the separate `powerbi-authoring` plugin for this read-only Fabric IQ workflow. For other bundles and update steps, see [Install Skills for Fabric](../../fundamentals/skills-for-fabric-install.md).

## Verify the setup

1. In GitHub Copilot CLI, run `/mcp get FabricIQ`. Complete the Microsoft Entra browser sign-in if prompted. Confirm that the server is connected and that its Fabric IQ tools are available. If you need to start sign-in again, run `/mcp auth FabricIQ`.
1. Run `/skills` to check that the Fabric IQ skill is available if you installed it.
1. Ask the CLI to find a report you can access, replacing the placeholders with your own names:

   ```text
   Use the Fabric IQ DiscoverArtifacts tool to find the <report-name> report in the <workspace-name> workspace.
   ```

Confirm that the CLI calls a Fabric IQ discovery tool and returns the intended report. This checks both tool access and your signed-in account's access to Fabric content. To test a question that runs a DAX query, follow [Test your connection](fabric-iq-mcp.md#test-your-connection).

If the tools don't appear, check the `FabricIQ` entry in your MCP configuration, restart the CLI, and repeat sign-in. If the connection works but the report isn't found, verify that your Microsoft Entra account can access it in Power BI. For other errors, see [Fabric IQ MCP troubleshooting](fabric-iq-mcp.md#troubleshooting).

## Related content

- [Get started with the Fabric IQ MCP server](fabric-iq-mcp.md)
- [Install Skills for Fabric](../../fundamentals/skills-for-fabric-install.md)
