---
title: Topics for semantic models (preview)
description: Learn how to create, maintain, and use model-owned topics to guide AI analysis of Power BI semantic models.
ms.topic: how-to
ms.date: 11/06/2026
ai-usage: ai-assisted
---

# Topics for semantic models (preview)

Topics are a type of semantic-model context that provides focused business guidance for AI experiences answering questions about a Power BI semantic model. This article explains how to create, maintain, and use model-owned topics. For the broader context concept, storage, and preview requirements, see [Context for AI agents](context-for-ai-agents.md).

A semantic model defines measures, columns, and relationships. Topics add business definitions, analysis procedures, and exceptions for specific subjects that the model's schema alone doesn't describe.

## Benefits and intended uses

Topics help an agent apply business knowledge to related questions without requiring users to repeat that guidance in every prompt. Organizing guidance by subject also gives model owners a focused place to review and maintain it as business rules change.

Use topics to:

- **Clarify business meaning:** Explain subject-specific terms and when to use particular measures, such as gross revenue versus net revenue.
- **Guide analysis:** Describe how to investigate a business question, including comparison periods, relevant breakdowns, and follow-up checks.
- **Explain exceptions:** Document exclusions, incomplete periods, seasonal effects, and other conditions that affect interpretation.
- **Handle ambiguity:** Explain which details the agent should clarify when a question doesn't provide enough information to apply the agreed analysis procedure.

For example, a customer-health topic can guide both "Which customers are declining?" and "Is this customer's drop seasonal?" using the same approved definitions and comparison rules. The topic supplies analytical guidance, not a fixed answer or an executable query.

## Topic behavior and preview scope

A topic provides guidance for a focused subject. Compatible answering experiences select relevant topics to interpret questions and guide analysis.

For example, a revenue-analysis topic can explain which revenue measure to use, how to compare equivalent periods, and when to exclude an incomplete period. The topic provides the business rules; the semantic model provides the data.

Don't use a relevance-selected topic as the only place for a rule that must apply to every question. Keep that guidance in **Prep data for AI** custom instructions.

## Authoring

Use the [context-authoring plug-in from Skills for Fabric](https://github.com/microsoft/skills-for-fabric/blob/main/skills/context-authoring-cli/SKILL.md) to draft, review, save, and maintain model-owned topics.

### Prerequisites

Before you start, meet the shared [workspace and user requirements](context-for-ai-agents.md#workspace-and-user-requirements), including client setup, authentication, capacity, licensing, model permissions, and any additional grounding permissions.

For testing, select a topic-capable answering experience from [Consumption](#consumption). Its availability is specific to topics; authoring support alone doesn't establish consumption support.

### Ground topic generation

The skill drafts topics from accessible metadata, existing guidance, and supplied source material. Review whether app- or report-specific choices should apply to other model questions.

| Grounding input | Use during topic generation |
| --- | --- |
| Model metadata | Ground references in actual measures, columns, descriptions, and relationships. Metadata establishes what exists, not every business rule. |
| Rayfin apps, Power BI reports, paginated reports, and Power BI report metadata | Identify business subjects, analysis patterns, and the measures, filters, and parameters used in existing experiences. App- or report-specific filters and definitions aren't automatically model-wide rules. |
| Existing Prep for AI instructions | Preserve applicable general guidance, identify scenario-specific detail to expand into topics, and flag contradictions. |
| Prep for AI schema selection | Check whether referenced objects are available in the effective AI schema, not just present in the full model. |
| Existing topics and verified answers | Identify existing coverage and curated question patterns. They are evidence for the draft, not permission to overwrite or convert them automatically. |
| Business-owner input | Confirm terminology, analytical rules, and exceptions that can't be established from the artifacts. |

Topic creation doesn't move or delete grounding inputs. Continue managing **Prep data for AI** through its existing experience. Topic creation doesn't migrate that configuration.

### Create a topic

1. Start your authoring client with the context-authoring skill loaded and its Fabric IQ MCP connection authenticated.
1. Provide the model or report URL and describe the topic. Replace `<report URL>` in this example with your report's URL:

   ```text
   Use the context-authoring skill to create a customer-health
   topic for this report: <report URL>.
   Include guidance for comparing seasonal changes with
   sustained declines.
   ```

1. Check the target model identified by the skill. If you provided a report, confirm that the skill targets its underlying model before approving a save.
1. Review the existing topics, AI instructions, and schema selection identified during inspection. Select an existing topic to update if it already covers the subject.
1. Provide any business definitions the skill can't establish from the model. Resolve conflicting definitions with the model owner.
1. Review the title, retrieval summary, keywords, and full body. Confirm that fields are in the effective AI schema, the summary states relevance, and report filters don't become unintended model-wide rules.
1. Request changes if needed. When the draft is correct, approve saving that exact topic to the identified model.
1. Check both the authored save and served availability results. Resolve any reported failure before relying on the topic.

### Example: Sales return on investment

This example shows how a topic can define return on investment (ROI) and identify the measures to use. It uses hypothetical measure names and a sales-campaign definition based on gross profit. Use your model's actual measures and a definition approved by the business owner, including cost, attribution, and reporting-period rules.

```markdown
# Sales return on investment

Use this guidance when sales users ask about ROI or the return on
a sales campaign's investment.

For this analysis, ROI is the net gain after sales investment,
divided by that investment. Use these measures:

- [Attributed net sales]: Campaign-attributed revenue after returns
  and discounts.
- [Attributed cost of goods sold]: Cost of the goods associated with
  those sales. This measure excludes the sales investment below.
- [Sales investment]: The campaign's sales and marketing spend,
  counted once and not included in cost of goods sold.

Calculate:

Attributed gross profit =
  [Attributed net sales] - [Attributed cost of goods sold]

ROI =
  (Attributed gross profit - [Sales investment]) / [Sales investment]

Format ROI as a percentage. For example, net sales of $100,000,
cost of goods sold of $60,000, and investment of $10,000 give
ROI of 300%: ($100,000 - $60,000 - $10,000) / $10,000.

Use the same campaign scope, approved attribution window, and
reporting period for all measures. For totals, calculate ROI from
the aggregated amounts; don't average individual ROI percentages.

If investment is zero or missing, report ROI as unavailable and
explain why. Don't substitute revenue divided by investment,
which doesn't account for costs.

If the campaign, period, attribution rule, or required measures
can't be established, ask for clarification rather than inventing
a definition or treating missing costs as zero.
```

### Example: Customer-health analysis

The following example describes one analysis procedure. Use definitions and comparison rules approved for your model.

```markdown
# Customer-health analysis

Use this guidance for questions about declining customer activity.

Compare equivalent periods before identifying a decline. Separate
seasonal changes from sustained changes. Use the model's approved
activity measure and the business owner's agreed comparison window.

If the question doesn't specify a comparison period and no approved
default exists, clarify the period rather than inventing one.

Don't classify a customer as at risk solely because one incomplete
period is lower than a completed period.
```

## Consumption

### Host availability

The following table shows semantic-model topic availability in hosts that support querying data through Fabric IQ, assuming all required host and tenant configurations, licenses, and data permissions are enabled. ✅ indicates availability.

| Host | Semantic-model topics |
| --- | --- |
| Microsoft Copilot Chat | ✅ |
| Cowork | ✅ |
| GitHub Copilot CLI (Fabric IQ skill/agent) | ✅ |
| GitHub Copilot app | ✅ |
| Public MCP | ✅ |
| Power BI Copilot report pane | ✅ |

### Consume semantic-model topics

A supported answering experience selects relevant model topics. You don't need to invoke the authoring skill for each business question.

Reading topics currently requires the **Contributor** workspace role or higher in the workspace that contains the semantic model.  This is a known issue, and temporary.

> [!WARNING]
> Row-level security (RLS) and object-level security (OLS) don't apply to workspace **Contributors**, **Members**, or **Admins**. Don't assign these roles to consumers who must remain restricted by RLS or OLS just to enable topic access.

When a semantic model is a source in a Data Agent, a supported semantic-model answering path can select and apply its model-owned topics. Using model-owned topics this way doesn't create an editable local copy or enable locally authored semantic-model source topics in the agent.

### Test a topic

1. Start a new conversation in the topic-capable answering experience selected during [consumption setup](#consume-semantic-model-topics).
1. Ask a question covered by the topic. For the preceding example, ask about a decline in customer activity.
1. Check that the answer uses the intended measures, comparison periods, exclusions, and interpretation. Inspect topic-use information if the experience provides it.
1. Ask an unrelated question and check that customer-health guidance isn't applied.
1. Repeat with different wording in each supported experience your users need.

Test with representative consuming users, not only the author account. See the shared [security considerations](context-for-ai-agents.md#security-considerations) for how model permissions affect testing.

If guidance isn't applied, see [Troubleshoot topic behavior](#troubleshoot-topic-behavior).

### Troubleshoot topic behavior

| Symptom | What to check |
| --- | --- |
| The skill can't save a topic | Confirm the target model, Write permission, workspace eligibility, and any reported validation or storage-limit error. |
| The topic was saved but isn't available to the answering service | Check the skill's authored and served results separately. Don't edit generated system context or repeat a save without checking the reported outcome. |
| A relevant question doesn't use the intended guidance | Check the topic's summary and keywords, referenced objects, existing instructions, and whether the consumer supports topics. Test in a new conversation. |
| A topic applies outside its intended subject | Narrow the topic's subject and retrieval summary, then retest both relevant and unrelated questions. |
| The skill reports a concurrent change | Inspect the latest topic and review the differences before approving an update. Don't overwrite another author's changes without review. |

### Considerations and limitations

The shared [preview limitations](context-for-ai-agents.md#preview-limitations), [storage guidance](context-for-ai-agents.md#where-context-is-stored), and [security considerations](context-for-ai-agents.md#security-considerations) also apply to topics.

- Reading topics currently requires the **Contributor** workspace role or higher in the workspace that contains the semantic model.
- Use one subject per topic and a summary that states when it applies.
- Don't store rules that must apply to every question only in a relevance-selected topic.
- Recheck references after schema, security, or business-rule changes.
- RLS and OLS don't apply to the workspace roles currently required to read topics. Don't elevate consumers who must remain restricted by RLS or OLS to enable topic access. Topic text also isn't automatically filtered by data-query security and might be exposed in an agent's context or instructions. Don't include secrets or information that topic consumers aren't authorized to see.
- The skill doesn't create topics inside Data Agents. Create model-owned topics on the model.

## Related content

- [Context for AI agents](context-for-ai-agents.md)
- [Use topics in a Fabric data agent](../../data-science/data-agent-topics.md)
- [Create a Fabric data agent](../../data-science/how-to-create-data-agent.md)
- [Prepare your data for AI](/power-bi/create-reports/copilot-prepare-data-ai)
