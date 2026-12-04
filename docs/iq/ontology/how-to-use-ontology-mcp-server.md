---
title: Use Ontology MCP Server (Preview)
description: Learn how to consume ontology (preview) as a Model Context Protocol (MCP) server.
ms.date: 11/06/2026
ms.topic: how-to
ai-usage: ai-assisted
---

# Consume ontology (preview) as an MCP server

Through the Model Context Protocol (MCP) server, AI systems can discover and interact with external tools in a structured way, extending beyond their own data and reasoning. Ontology (preview) can function as an MCP server, exposing an API so that external AI systems can interact with it through the MCP protocol. This capability helps integrate ontology into AI workflows.

[!INCLUDE [Fabric feature-preview-note](../../includes/feature-preview-note.md)]

>[!NOTE]
> The Ontology MCP endpoint URL is subject to change in future releases. Consumers should avoid hardcoding the URL in their applications or integrations.
>
> Due to a known issue, you can't currently use Service Principal to access the ontology MCP.

## Prerequisites

Before using ontology as an MCP server, make sure you have the following prerequisites:

* [A paid F2 or higher Fabric capacity](../../enterprise/fabric-features.md#feature-parity-list), or a [Power BI Premium per capacity (P1 or higher)](../../enterprise/licenses.md#workspace) capacity with [Microsoft Fabric enabled](../../admin/fabric-switch.md).
* **Users can create ontology (preview) items** and **Users can create Fabric items** [enabled on your Fabric tenant](overview-tenant-settings.md).
* An ontology (preview) item

## How it works

To create the MCP server endpoint, you need the URL of your ontology (preview) item.

To find the URL, follow these steps:

1. Open your ontology item in Fabric.
1. View the URL in the browser. The workspace ID follows `groups/`, and the ontology item ID follows `ontologies/`:

    ```text
    https://app.fabric.microsoft.com/groups/<workspace-ID>/ontologies/<ontology-item-ID>
    ```

    Copy the values of `<workspace-ID>` and `<ontology-item-ID>`. If the URL includes extra path segments or query parameters, copy only the two IDs.

1. Form the **MCP server URL** by entering the copied values into this string: `https://api.fabric.microsoft.com/v1/mcp/dataPlane/workspaces/<workspace-ID>/items/<ontology-item-ID>/ontologyEndpoint`.

You use this **MCP server URL** in the next section.

[!INCLUDE [mcp-server-vs-code](../../data-science/includes/mcp-server-vs-code.md)]

:::image type="content" source="media/how-to-use-ontology-mcp-server/mcp-json.png" alt-text="Screenshot showing the MCP file of the ontology." lightbox="media/how-to-use-ontology-mcp-server/mcp-json.png":::

## Enable agent mode

After adding the MCP server, enable **Agent Mode** in Visual Studio Code. In agent mode, VS Code acts as an orchestrator interface that connects your editor with MCP servers to interact with external tools like ontology. To enable it:

1. In VS Code, open chat (Ctrl + Shift + I).
1. Start the MCP server.

    :::image type="content" source="media/how-to-use-ontology-mcp-server/agent-mode-1.png" alt-text="Screenshot of starting the server in agent mode." lightbox="media/how-to-use-ontology-mcp-server/agent-mode-1.png":::

1. Confirm that the server is running. Then, enter any prompts to activate the mode.  

    :::image type="content" source="media/how-to-use-ontology-mcp-server/agent-mode-2.png" alt-text="Screenshot showing the running server and place for prompts in agent mode." lightbox="media/how-to-use-ontology-mcp-server/agent-mode-2.png":::

1. When agent mode is active, select an **orchestrator** to handle your queries. Available orchestrators in public preview include **GPT-5, GPT-4.1, Claude Sonnet 4.5, Gemini 2.5 Pro**, and many more. The orchestrator manages the flow of information between your queries in VS Code and the ontology MCP server.
