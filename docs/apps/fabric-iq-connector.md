---
title: Connect a Fabric app to Fabric IQ
description: Configure the Fabric IQ MCP connector and use the Rayfin SDK to ask questions, preserve conversation history, and handle cancellation and errors.
ms.reviewer: mksuni
ms.topic: how-to
ms.date: 11/14/2026
ai-usage: ai-generated
---

# Connect a Fabric app to Fabric IQ

Use the Fabric IQ Model Context Protocol (MCP) connector to ask questions about Power BI data from a Fabric app. The SDK manages requests, conversation history, and cancellation through your app's authenticated connector service.

The connector uses delegated authentication to access the source as the signed-in user. You don't need to configure a separate MCP endpoint or pass access tokens.

## Prerequisites

- A Fabric app with [Fabric authentication](fabric-authentication.md) configured.
- Compatible Rayfin CLI and SDK packages, including `@microsoft/rayfin-connector-fabric-iq-mcp`.
- An authenticated user with permission to access the intended Power BI data.
- The verified item identifier to pass to the `AskPowerBI` tool.

## Add the connector

Run the following command from your app project:

```powershell
npx rayfin connector add --type fabriciqmcp --name assistant
```

The command generates the connector configuration and SDK registration, including `fabricIqMcp()`. Run the package installation command that the CLI prints to install compatible dependencies.

You provide the Power BI item identifier when you ask a question, not when you add the connector. Omit `--workspace-id` and `--item-id`. To list this connector type, use `connector types`; `connector search` doesn't list it.

The generated top-level `connectors` declaration in `rayfin/rayfin.yml` has this shape:

```yaml
connectors:
  - name: assistant
    type: fabriciqmcp
    version: '1'
    operations:
      - name: executeQuery
    auth:
      type: delegated
    config: {}
```

Use `executeQuery` for the operation. If your configuration uses `all` from an earlier preview, replace it with `executeQuery` and apply the updated configuration.

The connector doesn't require a workspace, item, profile, or companion semantic-model connector in its configuration. The item identifier is supplied to each `ask` call instead. Don't store credentials, endpoints, headers, or conversation state in `config`.

Apply the connector configuration to the intended app deployment. For the deployment workflow, see [Deploy your app](deploy-app.md).

## Register the SDK client

Add the connector service to your app's existing client so it shares the app's sign-in session.

The following example shows explicit registration. Replace `<app-base-url>` and `<app-publishable-key>` with your app's runtime configuration values.

```typescript
import { RayfinClient } from '@microsoft/rayfin-client';
import { browserSession } from '@microsoft/rayfin-auth';
import { connectorsService } from '@microsoft/rayfin-connectors';
import {
  fabricIqMcp,
  createFabricIqMcpConnectorClient,
  type FabricIqMcp,
} from '@microsoft/rayfin-connector-fabric-iq-mcp';

type AppConnectors = { assistant: FabricIqMcp };

const client = RayfinClient.create({
  baseUrl: '<app-base-url>',
  publishableKey: '<app-publishable-key>',
  auth: browserSession(),
  services: {
    connectors: connectorsService<AppConnectors>({
      configs: { assistant: { connector: 'fabriciqmcp' } },
      runtime: { assistant: fabricIqMcp() },
    }),
  },
});

const assistant = createFabricIqMcpConnectorClient(
  client.connectors.assistant,
);
```

Use the same connector name, `assistant`, in the configuration, service registration, and runtime registration.

Authenticate the existing client before using the wrapper. Follow [Configure Fabric authentication](fabric-authentication.md) for the sign-in flow that matches your host.

## Ask a question and continue the conversation

Call `assistant.ask(artifactId, messages, options?)`. Although the SDK parameter is named `artifactId`, supply the verified Power BI item identifier that the `AskPowerBI` tool expects. It must be a nonzero GUID, not the Fabric app's identifier or a connector alias.

The method returns a `FabricIqMcpChatResponse` with:

- `result`: The completed tool result, including `content`, optional `structuredContent`, and any resources supplied by the service.
- `messages`: A new history snapshot containing the supplied conversation and the complete assistant result.

For example, reuse `first.messages` for the next turn:

```typescript
async function askTwoQuestions(artifactId: string) {
  const first = await assistant.ask(artifactId, [
    { role: 'user', content: 'What were sales last month?' },
  ]);
  if (first.result.isError) {
    throw new Error('Fabric IQ could not answer the first question.');
  }

  const second = await assistant.ask(artifactId, [
    ...first.messages,
    { role: 'user', content: 'Break those down by region.' },
  ]);
  if (second.result.isError) {
    throw new Error('Fabric IQ could not answer the follow-up question.');
  }

  return second;
}
```

Handle rejections from this function in your UI, and render `result` according to its content types. A completed MCP tool call can still return `isError: true`; don't present that result as a successful answer.

Pass the returned `messages` into the next call to preserve the conversation, including structured content and resources. The last user message is the new question; preceding messages provide context.

Maintain a separate history for each independent conversation. The query limit is 20,000 characters, and the serialized prior-history limit is 40,000 characters. Oversized requests fail before transport instead of silently truncating history. Start a new conversation when the history no longer fits.

Use `createFabricIqMcpConnectorClient()` to access `ask()`. The underlying `client.connectors.assistant` exposes `executeQuery` instead.

## Cancel a request and show task status

Pass an `AbortSignal` to each turn. The following helper connects a **Cancel** button to the current request and uses text-only status rendering:

```typescript
import type {
  FabricIqMcpChatMessage,
} from '@microsoft/rayfin-connector-fabric-iq-mcp';

async function askWithCancellation(
  artifactId: string,
  messages: readonly FabricIqMcpChatMessage[],
  cancelButton: HTMLButtonElement,
  statusElement: HTMLElement,
) {
  const controller = new AbortController();
  const cancel = () => controller.abort();
  cancelButton.addEventListener('click', cancel);
  cancelButton.disabled = false;

  try {
    const response = await assistant.ask(artifactId, messages, {
      signal: controller.signal,
      onTaskUpdate: ({ status }) => {
        if (!controller.signal.aborted) {
          statusElement.textContent = status;
        }
      },
    });
    if (response.result.isError) {
      throw new Error('Fabric IQ could not complete the request.');
    }
    statusElement.textContent = 'Completed';
    return response;
  } catch (error) {
    statusElement.textContent = controller.signal.aborted
      ? 'Cancelled'
      : 'The request failed. Check your access and try again.';
    throw error;
  } finally {
    cancelButton.removeEventListener('click', cancel);
    cancelButton.disabled = true;
  }
}
```

Catch the returned promise's rejection in the caller. Keep this helper scoped to one active request; if the user starts a replacement request, cancel the previous request and ignore its late callbacks.

Aborting a request also asks the service to cancel the task. Each HTTP request has a five-minute deadline, but the complete task can take longer. Use an `AbortController` if your app needs an overall time limit.

Use `onTaskUpdate` for status and the optional `onTaskProgress` callback for service-provided progress details. Progress can contain customer data. Display it as text, keep it out of logs and conversation history, and don't execute queries included in it. Show a percentage only when the service provides a total.

Call and await `assistant.close()` when the conversation ends or the user signs out. Closing cancels active tasks and releases the MCP client. Handle cleanup failures and create a new client for the next conversation.

## Handle errors without replaying tool calls

Calls to `ask()` reject if the connector, authentication, or network request fails, or if you cancel the request. Handle the error in your UI rather than displaying a successful answer.

- `FabricIqMcpHttpError`, exported by the connector package, identifies an unsuccessful upstream HTTP response. Its `status` is the upstream status; its message doesn't expose the response body.
- `FabricIqMcpAdapterError`, exported by the connector package, identifies adapter or response-contract failures.
- A completed tool result with `isError: true` is distinct from a rejected request. Check it before presenting success.
- If polling and remote cancellation both fail, an `AggregateError` can retain both failures.

Keep response headers, histories, progress, and customer data out of logs. Don't retry tool calls automatically, even if the service provides retry guidance. After an authentication failure, sign in again and create a new client before submitting another request.

## Verify the integration

Before making the experience available to users:

1. Confirm that the deployed connector declaration uses `fabriciqmcp`, delegated authentication, and `executeQuery`.
1. Sign in as a user with access to the intended source, and ask a question with the verified item identifier.
1. Ask a follow-up question by using the returned history, and verify that the complete previous result remains in context.
1. Cancel an active request, and confirm that your UI stops accepting its updates.
1. Test a user without source access, an invalid item identifier, and a failed authentication session. Confirm that each scenario produces an actionable failure rather than a successful answer.
1. Close the wrapper when its owner is disposed, and handle any cleanup failure.

Test the connector in the Fabric environment where you plan to deploy the app.

## Related content

- [Connect Fabric Apps to Fabric data](connectors.md)
- [Configure Fabric authentication](fabric-authentication.md)
- [Migrate from SDK 1.x to 2.x](migrate-sdk-2.md)
