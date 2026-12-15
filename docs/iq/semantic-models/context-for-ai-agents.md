---
title: Context for AI agents (preview)
description: Learn what context adds to semantic models, how it is stored and used by AI agents, and the current preview's licensing, workspace, and permission requirements.
ms.topic: overview
ms.date: 11/06/2026
ai-usage: ai-assisted
---

# Context for AI agents (preview)

Context for AI agents is authored business knowledge that helps AI agents understand and use your Fabric data. For a Power BI semantic model, context adds terminology, definitions, analysis rules, and exceptions that the model's schema alone doesn't describe.

**OneLake context** stores this knowledge alongside the semantic model in OneLake. Compatible AI experiences can use model-owned context when interpreting questions and working with the model's data. Context belongs to the model, even when a report is used as an authoring reference.

A schema tells an agent which objects and fields exist. Context explains what those objects mean to the business and how to use them. For example, a question about "revenue growth" might require an approved definition of revenue, equivalent comparison periods, and a rule for excluding incomplete periods.


## Goals and benefits

Authored context helps teams:

- **Reduce ambiguity:** Explain terminology, business definitions, and analytical exceptions that aren't evident from the schema.
- **Reuse business knowledge:** Maintain approved guidance rather than repeating it in every prompt or independently recreating it in each answering experience.
- **Make recurring analysis more consistent:** Apply approved business definitions, comparison rules, and analysis procedures across related questions.
- **Review and maintain guidance:** Give owners an identifiable place to update context when definitions, schemas, or business rules change.

Context supplements the data and its permissions. It doesn't grant access, replace the source's data model or query engine, or guarantee a correct answer.

## How context works

An author captures business knowledge, reviews it against the semantic model and approved definitions, and saves it through the supported authoring experience, today via a skill in a supported CLI environment. An AI experience that supports the saved context can then use it to interpret a question and guide analysis.
Authors can update the stored guidance as definitions and analytical requirements change, rather than requiring users to repeat that knowledge in every prompt.

Authoring and consumption are separate capabilities. Saving context doesn't enable a new answering experience or prove that it used the guidance. Test the context in the supported experiences your users need.


## Storage and licensing

### Where context is stored

OneLake stores semantic-model context with the model. Authored content and the service-managed representation that answering agents use have separate roles. Their storage paths depend on the context type. For example, topics use `Context/Topics` for authored content and `SystemContext/Topics` for the served representation.

You can't directly edit these storage paths. Use the context-authoring skill to create or update user context. Don't edit generated system context.

Saving content, making its served representation available, and applying it to an answer are separate outcomes. Check the skill's authored and served results, and then test answer-time use. A successful save doesn't prove that every answering experience received or used the change.

### Workspace and user requirements

The following requirements apply to semantic-model context authoring in the current preview, which supports topics.

#### Authoring client and authentication

- Get the [context-authoring plug-in from Skills for Fabric](https://github.com/microsoft/skills-for-fabric/blob/main/skills/context-authoring-cli/SKILL.md).
- The complete Fabric context-authoring skill bundle loaded in an agent client, such as GitHub Copilot CLI, GitHub Copilot in Visual Studio Code, or Claude Code. The bundle includes instructions, references, helper scripts, and required companion skills. Copying only `SKILL.md` isn't sufficient.
- A license or entitlement to use the chosen AI host. For GitHub Copilot CLI, see [Installing GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli).
- Azure CLI installed and signed in with your Microsoft Entra work or school account. The client must be able to run Azure CLI and the required helper scripts in its execution environment. Tools installed on your laptop might not be available to a remote agent session.
- An authenticated [Fabric IQ MCP connection](../connectors/fabric-iq-mcp.md) using Streamable HTTP and Microsoft Entra delegated OAuth. Some clients require an [Entra app registration](../connectors/fabric-iq-mcp.md#clients-that-require-an-app-registration).

The client must display the complete proposed context, collect explicit save approval, and report the result. MCP connectivity alone isn't sufficient. The client must load and execute the complete authoring workflow.

AI-client sign-in and Fabric sign-in are separate. The Entra identity used for Fabric operations must have the required model and source permissions.

There's no separate Fabric Skills license or Microsoft 365 Copilot add-on requirement solely to run the skill. AI-client entitlement is separate from Power BI licensing and capacity.

#### Item capacity and workspace type

The model's workspace must be assigned to **Fabric capacity (F SKU)** or **Power BI Premium capacity (P SKU)**. Fabric must also be enabled for P capacities. Pro/shared and PPU workspaces aren't supported for context storage in this preview.

This restriction concerns **workspace hosting**, not the author's license. Pro- or PPU-licensed authors can author context in an eligible F/P workspace with the required permissions. A capacity elsewhere in the tenant doesn't change the model's workspace assignment.

#### User license and model permissions

- Power BI Pro or PPU license. Free entitlement isn't sufficient.
- Model Write permission, for example through workspace Contributor, Member, or Admin. Build alone isn't sufficient.
- Read access to any reports or other items used to draft context.

Fabric IQ MCP's read-only operations don't require Build or F/P hosting. The requirements above apply to saving model-owned context in this preview.

#### Additional permissions for grounding

Some grounding operations require more than read access:

| Operation | Additional requirement |
| --- | --- |
| Export a report or paginated report definition | Read and Write on the report. If export is unavailable, accessible metadata or an owner-provided definition can support drafting. |
| Run the skill's deeper model checks through the Power BI Execute Queries REST API | Read and Build permission on the model, and the **Dataset Execute Queries REST API** tenant setting enabled. Reading measure expressions also requires Write permission. |
| Export Verified Answers through the hosted Power BI Authoring MCP server | The hosted server must be enabled by the **Users can use the Power BI Model Context Protocol server endpoint** tenant setting. This setting doesn't control Fabric IQ MCP. |

The skill reports checks that couldn't run. Review these evidence gaps before approving the content.

#### Requirements for testing and consumption

Use an answering experience that supports the context type you're using, with its required licenses, model access, capacity, and tenant settings. For current topic support, see [Consumption](topics.md#consumption). Authoring support alone doesn't establish consumption support.

- Reading topics currently requires the **Contributor** workspace role or higher in the workspace that contains the semantic model.

> [!WARNING]
> RLS and OLS don't apply to workspace **Contributors**, **Members**, or **Admins**. Don't assign these roles to consumers who must remain restricted by RLS or OLS just to enable topic access.

## Context types and availability

The context type determines how an agent uses the authored knowledge. A topic provides guidance for a focused subject, such as business definitions or analysis procedures. A query template defines a reviewed executable query pattern. These types serve different purposes and aren't interchangeable.

The current semantic-model preview supports **topics.** Query templates are supported in certain Data Agent configurations. That support doesn't establish model-owned template support.

See [Topics for semantic models](topics.md) for topic behavior, authoring, supported answering experiences, and use through a Data Agent.


## Security considerations

Context doesn't expand access to data. Queries run under the permissions of the consuming identity. However, [row-level security (RLS)](../../security/service-admin-row-level-security.md#use-rls-with-workspaces-in-power-bi) and [object-level security (OLS)](../../security/service-admin-object-level-security.md#considerations-and-limitations) don't apply to workspace **Contributors**, **Members**, or **Admins**. These roles meet the current topic-reading requirement but aren't suitable for consumers who must remain restricted by RLS or OLS.

Data-query security doesn't automatically filter authored context. For example, a consuming agent might receive topics as part of its instructions (its metaprompt). Users might be able to inspect that guidance and learn about tables, columns, or business information described in the topics.

Review context before saving it. Don't include secrets, unnecessary sensitive data, or metadata that its consumers aren't authorized to see. Treat context as authored knowledge, not as an access-control mechanism.

## Preview limitations

The following limitations describe semantic-model context in the current preview:

| Capability | Limitation |
| --- | --- |
| Supported context | Topics are supported. Query templates stored directly on semantic models are not yet supported. |
| Authoring experience | Use the context-authoring skill. A dedicated topic editor in Prep data for AI and a publicly documented semantic-model context-authoring REST API aren't yet included. |
| Workspace hosting | Pro/shared and PPU workspaces aren't supported for context storage. Use an eligible F/P workspace. |
| Prep for AI migration | Authoring context doesn't yet migrate existing **Prep data for AI** instructions or schema selection. Topic authoring takes existing instructions into account, and consumption experiences continue to apply those instructions alongside topics. |
| Git integration and CI/CD | OneLake user context folders don't yet support CI/CD. |

Source metadata is maintained through the source's modeling or metadata tools, not authored by the context-authoring skill. General model instructions and schema selection remain in existing Prep for AI configuration; the skill can inspect them as grounding but doesn't author or migrate them.

## Troubleshoot context behavior

If an answer doesn't reflect the intended context, check the outcomes separately:

1. **Authored state:** Was the intended content saved to the correct semantic model?
1. **Served state:** Is the saved content available to the answering service? Check the skill's authored and served results separately.
1. **Consumer support:** Does the chosen answering experience and toolset support the context type and owner?
1. **Answer-time use:** Was the relevant context used, and did the analysis follow its guidance? A correct answer alone doesn't prove context use.

For model-topic checks and recovery, see [Troubleshoot topic behavior](topics.md#troubleshoot-topic-behavior).

## Related content

- [Topics for semantic models](topics.md)
- [Use topics in a Fabric data agent](../../data-science/data-agent-topics.md)
- [Data agent configurations](../../data-science/data-agent-configurations.md)
- [Create a Fabric data agent](../../data-science/how-to-create-data-agent.md)
- [Prepare your data for AI - AI instructions](/power-bi/create-reports/copilot-prepare-data-ai-instructions)
- [Prepare your data for AI - Verified answers](/power-bi/create-reports/copilot-prepare-data-ai-verified-answers)
