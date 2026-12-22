---
title: Create and run Fabric IQ evaluations with GitHub Copilot CLI
description: Learn how to build question sets, run isolated answer sessions, and score Fabric IQ answers from GitHub Copilot CLI.
author: fabiovillatoroPM
ms.author: fvillatoro
ms.reviewer: svredevoogd
ms.service: fabric
ms.subservice: iq
ms.topic: how-to
ms.date: 12/09/2026
ai-usage: ai-assisted
---

# Create and run Fabric IQ evaluations with GitHub Copilot CLI

Use GitHub Copilot CLI to create repeatable evaluations for answers grounded in Power BI reports and semantic models. This workflow helps you create question sets, keep answer generation separate from scoring, and compare results over time.

The Fabric IQ MCP server exposes the same Fabric IQ tools regardless of which supported client calls it. However, each host, such as Microsoft 365 Copilot, Copilot Cowork, or GitHub Copilot CLI, adds its own system instructions, context, model, and orchestration. A CLI evaluation is therefore a useful signal of how well your Power BI content supports business questions, but it doesn't predict an identical answer in another host.

The pattern has two parts:

1. **Generate:** Create questions and known-good answers grounded in the live report or semantic model.
1. **Run:** Ask isolated agents to answer the questions without seeing the known-good material, and then score their answers.

## Prerequisites

Before you begin:

- Install and sign in to GitHub Copilot CLI.
- [Set up and authenticate the Fabric IQ MCP server](../connectors/fabric-iq-mcp.md#set-up-github-copilot-cli), and complete both [connection tests](../connectors/fabric-iq-mcp.md#test-your-connection).
- Optionally install [Skills for Fabric](/fabric/fundamentals/skills-for-fabric-install) for the recommended Fabric IQ experience. The evaluation pattern and the two skills in this article don't depend on that plugin.
- Confirm that you can access at least one Power BI report or semantic model. Fabric permissions, row-level security (RLS), and object-level security (OLS) continue to apply.

The evaluation workflow uses the current Fabric IQ tools:

- `DiscoverArtifacts`
- `ResolveFabricItem`
- `GetReportMetadata`
- `GetSemanticModelSchema`
- `ValueSearch`
- `ExecuteQuery`

Use the runtime `tools/list` response as the authoritative tool list and schema. The service can add tools or fields over time.

## Create an evaluation store

Keep evaluation definitions and results in one folder that you control. The default used in this article is `./FabricIQEvaluations`. You don't need to create these folders manually. The generator skill creates them when it builds your first suite.

```text
FabricIQEvaluations/
├── suites.yaml
└── evals/
    └── <slug>/
        ├── seq-<theme>.eval.yaml
        ├── individual.eval.yaml
        └── reports/
```

- `suites.yaml` is an optional catalog of suites.
- Each folder under `evals/` represents one report or semantic model.
- `seq-<theme>.eval.yaml` contains one multi-turn conversation.
- `individual.eval.yaml` contains standalone questions.
- `reports/` is created on the first run and contains timestamped results.

This layout works well in a Git repository. You can review changes to suites, compare reports over time, and restore earlier definitions.

## Define the evaluation format

An evaluation file describes one set of related tests. Its top-level fields define the set and how the runner handles its items.

| Field | Required | Value |
| --- | --- | --- |
| `suite` | Yes | Human-readable string shown in reports, such as `Sales performance drill-down`. It isn't an ID. |
| `type` | Yes | `individual` for standalone questions or `sequence` for one ordered conversation. |
| `description` | No | Short string that explains the business scenario or purpose of the file. |
| `defaults.pass_threshold` | No | Integer from 0 through 100. The default is 70. Individual items can override it. |
| `questions` | For `individual` | List of standalone question items. Each question runs without context from another question. |
| `turns` | For `sequence` | Ordered list of conversation turns. Later turns can rely on earlier context. |

Use `questions` or `turns`, not both, in one file.

```yaml
suite: Sales performance drill-down
type: sequence
description: Tests a realistic sales-analysis conversation.
defaults:
  pass_threshold: 70
turns:
  - id: find-report
    question: "Find the <report-name> report in the <workspace-name> workspace and return its report ID."
    expected: "Returns <verified-report-id>."
    assertions:
      - "Includes the exact verified report ID: <verified-report-id>."
    tags: [discovery]

  - id: sales-by-region
    question: "Using only that report, show total sales by region."
    expected: "Returns the regional breakdown from the live semantic model."
    expected_query:
      - id: sales-by-region
        dialect: dax
        query: |
          EVALUATE
            SUMMARIZECOLUMNS(
              'Region'[Region],
              "Total Sales", [Total Sales]
            )
    assertions:
      - "Includes every region returned by the live query."
    pass_threshold: 75
    tags: [sales, region]
```

This example shows the file structure. Before you run it, replace the report and workspace placeholders, ID placeholder, table, column, measure, expected text, and query with values verified against your target.

Each question or turn supports:

| Field | Required | Purpose |
| --- | --- | --- |
| `id` | Yes | Stable identifier that appears in reports. |
| `question` | Yes | Exact text sent to the answering agent. |
| `expected` | Yes | Human-readable description of the known-good answer. |
| `expected_query` | No | List of self-contained `{id, dialect, query}` entries. For this Fabric IQ workflow, use `dax`. |
| `assertions` | No | Plain-language scoring checks that aren't shown to the answering agent. |
| `pass_threshold` | No | Item-level score required to pass. |
| `tags` | No | Labels for grouping or filtering results. |

Follow these rules:

- Put grounding instructions, such as "answer only from the specified report," in `question`. Assertions are scoring checks and are never shown to the answering agent.
- Store the query, not only the returned number. The runner re-executes each `expected_query` when it scores the answer.
- Use `dialect: dax`. The Fabric IQ `ExecuteQuery` tool runs DAX against Power BI semantic models.
- Make every expected query self-contained. Include all filters needed for that item instead of relying on earlier conversation turns.
- Don't freeze a calculated forecast, projection, or recommendation as a fixed value. Describe the required method or bounds in an assertion.
- Omit `expected_query` when the question only finds a report or semantic model, returns an ID, or checks metadata without a data query.
- Re-execution handles data drift. It doesn't handle schema drift, such as a renamed measure or column, so keep the stored queries current.

## Create the generator skill with Copilot CLI

Start GitHub Copilot CLI in the folder where you want to keep `FabricIQEvaluations`. Ask the CLI to create the personal skill for you. To share the skill through a Git repository instead, replace the personal path with `.github/skills/generate-eval/SKILL.md`.

Copy the following prompt into GitHub Copilot CLI. Review and customize the skill instructions before you submit the prompt.

`````text
Create a personal Copilot skill at `~/.copilot/skills/generate-eval/SKILL.md`.
Create the parent folders if they don't exist. If the file already exists, show me the
differences and ask before replacing it. Use the following content:

````markdown
---
name: generate-eval
description: Creates grounded Fabric IQ evaluation suites for Power BI reports or semantic models. Use when asked to generate, author, or create a Quick, Solid, or Custom evaluation.
---

Create a draft evaluation suite under `./FabricIQEvaluations/evals/<unique-slug>/`.
Never overwrite an existing suite.

Every evaluation file must use this contract:
- Top level: `suite` (human-readable string), `type` (`individual` or `sequence`),
  optional `description`, and optional `defaults.pass_threshold` (default 70).
- Use `questions` when `type: individual` and `turns` when `type: sequence`.
- Every question or turn requires `id`, `question`, and `expected`.
- Query-grounded items use `expected_query` as a list of entries with `id`,
  `dialect: dax`, and a self-contained `query`.
- Items can also include `assertions`, `pass_threshold`, and `tags`.

- Resolve the requested report or semantic model by name, workspace, or browser URL.
  Ask the user to choose if the result is ambiguous.
- Record the real workspace, report, and semantic model IDs.
- Inspect report pages, visuals, and fields, or model tables, columns, measures, and relationships.
- If verified answers or suggested questions are available in the model metadata, use them
  as candidate questions, but verify every answer against the live model.
- Use the requested size:
   - Quick: one sequence with 5-20 turns.
   - Solid: 5-15 sequences with 5-20 turns each.
   - Custom: ask for the number of sequences, individual questions, and topics.
- Start every sequence by asking the answerer to find the target and return its real ID.
  Follow with realistic drill-downs that depend on earlier turns.
- Ground every expected value by running a live DAX query. Save the exact self-contained query
  in `expected_query`. Never invent values, IDs, labels, or filters.
- Add 2-4 focused assertions per item. Put answerer instructions in `question`, not assertions.
- Don't store a derived forecast or projection as a fixed value. Assert its method instead.
- Write sequence files as `seq-<theme>.eval.yaml` and standalone questions as
  `individual.eval.yaml`. Use a default pass threshold of 70.
- Optionally add or update the suite in `FabricIQEvaluations/suites.yaml` without removing
  other entries.

Treat every generated suite as a draft. Tell the user to review every question, query,
expected answer, and assertion before trusting the scores.
````

After creating the file, show me its full path and verify that the YAML frontmatter contains
the required `name` and `description` fields.
`````

The CLI creates the folders and `SKILL.md` file. Run `/skills reload`, and then verify that Copilot loaded the skill:

```text
/skills get generate-eval
```

Check that the command displays:

- The skill name `generate-eval`.
- The expected personal or project file location.
- The description from the template.

Generate a suite with a prompt such as:

```text
/generate-eval Generate a Quick eval for the <report-name> report in the <workspace-name> workspace.
```

Replace `<report-name>` and `<workspace-name>` with your report and workspace names before submitting the prompt.

### Verify the generated suite

> [!WARNING]
> A generated suite is a draft. Live grounding makes an expected answer plausible, not guaranteed. The generator can choose the wrong measure, miss a report filter, or misunderstand a business definition. A wrong golden answer can still produce a passing score. Review every expected value and query before using the results.

After generation, ask the CLI to show the suite folder and summarize every generated file:

```text
Show me the files created for this evaluation suite. For each *.eval.yaml file, list its
suite, type, item IDs, expected queries, assertions, and pass thresholds. Flag missing
required fields, placeholder IDs, and queries that aren't self-contained.
```

Review these locations:

| Location | What to verify |
| --- | --- |
| `FabricIQEvaluations/evals/<slug>/` | The CLI created a new, uniquely named suite folder and didn't replace another suite. |
| `seq-<theme>.eval.yaml` | Each sequence starts by finding the correct report or semantic model and then uses realistic ordered drill-downs. |
| `individual.eval.yaml` | Each standalone question includes all context needed to answer it. This file is present only when requested. |
| `expected` and `assertions` | IDs, labels, filters, and expected behavior match the intended business definition. |
| `expected_query` | Each query runs successfully, includes its own filters, and returns the value described by `expected`. |
| `suites.yaml` | If present, the catalog points to the correct suite folder without removing existing entries. |

> [!TIP]
> **Expand your evaluation suite.** A Quick suite generates one sequence of 5–20 turns, so a suite with five turns is only a starting point. To expand an existing suite, open `FabricIQEvaluations/evals/<suite-folder>/seq-<theme>.eval.yaml`. Replace `<suite-folder>` with your generated folder name and `<theme>` with the theme in the sequence filename. Add turns with unique IDs, grounded `expected` answers, and any self-contained `expected_query` and assertions.
>
> You can add another `seq-<theme>.eval.yaml` file for a separate conversation. To add standalone questions, edit `individual.eval.yaml` in the same folder, or create it with `type: individual` and a `questions` list if it doesn't exist. Verify each new answer and query against the live model before running the suite. To generate a larger **new** suite, ask `/generate-eval` for a Solid or Custom evaluation; the generator doesn't overwrite existing suites.

During generation, the skill should:

- Resolve the target to real IDs and ask for clarification when multiple items match.
- Inspect the report structure or semantic model schema.
- Create realistic questions and drill-down sequences.
- Run each required query against the live model.
- Store the query and its descriptive result.
- Use a unique suite slug instead of overwriting an existing suite.

If Prepare for AI content, such as verified answers or suggested questions, is available through the current metadata, use it to seed the first suite. Verify each candidate against the live model. The live result takes precedence over a stored or suggested answer.

## Create a restricted answerer agent

An isolated context doesn't prevent a sub-agent from reading files that its tools can access. Create a custom answerer agent that can use only the six Fabric IQ MCP tools. It can't read the evaluation YAML, previous reports, shell output, or other local files. To share the agent through a Git repository, use `.github/agents/fabric-iq-eval-answerer.agent.md` instead of the personal path.

Copy this prompt into GitHub Copilot CLI:

`````text
Create a personal custom agent at
`~/.copilot/agents/fabric-iq-eval-answerer.agent.md`.
Create the parent folders if they don't exist. If the file already exists, show me the
differences and ask before replacing it. Use the following content:

````markdown
---
name: fabric-iq-eval-answerer
description: Answers isolated Fabric IQ evaluation questions without access to golden files. Use only when the run-eval skill delegates an evaluation question or sequence.
tools:
  - FabricIQ/DiscoverArtifacts
  - FabricIQ/ResolveFabricItem
  - FabricIQ/GetReportMetadata
  - FabricIQ/GetSemanticModelSchema
  - FabricIQ/ValueSearch
  - FabricIQ/ExecuteQuery
strict-tools-list: true
---

Answer only the evaluation question or ordered sequence provided by the orchestrator.
Use the FabricIQ MCP tools to resolve and query the specified report or semantic model.
Don't guess unavailable values.

For each item, return the answer under `=== ANSWER <id> ===`.
Then return the exact DAX query you executed under `=== QUERIES <id> ===`.
If you didn't run a query, return `none`.

For a sequence, process turns strictly in order and preserve the conversation context.
Return every turn in the final response. Don't read or request expected answers, assertions,
golden queries, evaluation files, previous reports, or other questions.
````

After creating the file, show me its full path. Verify that `tools` contains exactly the six
`FabricIQ/<tool-name>` entries shown above and that `strict-tools-list` is `true`.
`````

Restart GitHub Copilot CLI after adding the agent. Run `/agent` and select `fabric-iq-eval-answerer`. Ask it to run `DiscoverArtifacts` and return one Power BI report that you can access. A successful tool call confirms that the agent received its Fabric IQ tools. Return to the default agent before continuing. If the tool isn't available, don't run an evaluation; confirm the six tool selectors in the agent file and restart the CLI.

## Create the runner skill with Copilot CLI

Ask GitHub Copilot CLI to create the runner skill. To create a shared project skill, replace the personal path with `.github/skills/run-eval/SKILL.md`.

The runner must separate the judge from the agents that answer questions. The orchestrator reads the golden answers, so it must never answer an evaluation question itself.

Copy the following prompt into the CLI and review it before submission:

`````text
Create a personal Copilot skill at `~/.copilot/skills/run-eval/SKILL.md`.
Create the parent folders if they don't exist. If the file already exists, show me the
differences and ask before replacing it. Use the following content:

````markdown
---
name: run-eval
description: Runs Fabric IQ evaluation YAML files with isolated answerers, scores answers against live grounded references, and writes timestamped reports. Use when asked to run, execute, or score an evaluation suite.
---

Run the requested `*.eval.yaml` files. You are the orchestrator and judge. Never answer an
evaluation question yourself.

- Parse every file in the suite folder. Skip malformed files, report the error, and continue.
  Apply pass thresholds in this order: item, file default, 70.
- Before answering or scoring questions, delegate a harmless Fabric IQ discovery check to
  `fabric-iq-eval-answerer`. If the answerer can't call a Fabric IQ tool, stop the run and
  report an infrastructure-blocked result. Don't score items or report them as failed.
- Keep golden material isolated:
   - Answerers receive only the exact question text and optional run context.
   - Never send `expected`, `expected_query`, `assertions`, or other golden material.
   - Delegate only to `fabric-iq-eval-answerer`, whose strict tool list contains only the six
     explicit `FabricIQ/<tool-name>` selectors.
- For `individual`, delegate each question to a fresh `fabric-iq-eval-answerer` sub-agent.
- For `sequence`, delegate the complete turn list to one `fabric-iq-eval-answerer` sub-agent. Instruct it to:
   - Work strictly in order without answering later turns first.
   - Preserve conversation context across the turns.
   - Return every answer under `=== ANSWER <id> ===`.
   - Return its exact DAX under `=== QUERIES <id> ===`, or `none`.
   - Keep each answer concise enough to return every turn in its final response.
   Never simulate a sequence with a fresh agent for each turn.
- Re-run every golden `expected_query` in the judge context. Use the fresh result as the
  numeric reference instead of trusting a stored number.
- Score each answer from 0-100. Write a 1-3 sentence rationale, evaluate every assertion,
  and pass the item when its score meets the effective threshold. Reward an honest inability
  to determine a value; penalize invented specifics.
- Report these optional signals separately without changing the score:
   - Query match: whether the answerer's query produces the same result.
   - Data drift: whether the fresh result differs from the stored expected text.
   - Query difference: on failures, summarize filter, function, grouping, or measure differences.
- Write `reports/eval-report-<YYYYMMDD-HHMMSS>.md` and an optional matching JSON file.
  Never overwrite an earlier report.
- Show a per-item table in the session with ID, score, pass/fail, query match, and drift.
````

After creating the file, show me its full path and verify that the YAML frontmatter contains
the required `name` and `description` fields.
`````

Reload and verify that Copilot loaded the skill:

```text
/skills reload
/skills get run-eval
```

Open the reported `SKILL.md` path and confirm that the isolation rules are present before you run an evaluation.

Run a suite:

```text
/run-eval Run an evaluation on FabricIQEvaluations/evals/<suite-folder>.
```

Add safe run context when needed:

```text
/run-eval Run an evaluation on FabricIQEvaluations/evals/<suite-folder> for workspace <workspace-name>.
```

Replace `<suite-folder>` with the folder name created under `FabricIQEvaluations/evals/` and `<workspace-name>` with your workspace name. The runner reads the evaluation files in that folder.

### Sequence evaluation limitations

The starter runner sends a complete sequence to one isolated answerer in a single request. It asks for answers in order, but the answerer can see later questions before answering earlier ones. This run doesn't reproduce an interactive exchange in which each follow-up is revealed only after the previous answer. Review missing, mislabeled, or out-of-order answers rather than treating the sequence score as proof of interactive behavior.

## Score and report results

For each item, the judge:

1. Reruns each golden query to get the current reference value.
1. Compares the answer with the fresh reference and the assertions.
1. Assigns a score from 0 through 100 and a short rationale.
1. Marks the item as passed when the score meets the item threshold, file default, or 70.
1. Optionally compares the answerer's query result with the golden query result.
1. Flags data drift when the live result differs from the value described in `expected`.
1. On a failure, explains meaningful query differences, such as missing filters or different grouping.

The process skips and reports a malformed evaluation file. It doesn't stop the remaining files from running.

Write results to the suite's `reports/` folder:

```text
reports/
├── eval-report-<YYYYMMDD-HHMMSS>.md
└── eval-report-<YYYYMMDD-HHMMSS>.json
```

Use timestamped, append-only reports so you can compare quality after changes to measures, metadata, report design, model instructions, or verified answers. Also display a per-question results table in the CLI session.

After a run, ask the CLI to validate its output:

```text
Verify the latest evaluation run. Show the per-item results table, confirm that the Markdown
report wasn't overwritten, and check that every scored item has an answer, score, rationale,
threshold, and assertion results. List any skipped or malformed files.
```

Review:

- The per-question table displayed in the session.
- The newest `reports/eval-report-<timestamp>.md`.
- The optional matching JSON report.
- Any failed assertions, query mismatches, data-drift flags, or malformed-file warnings.

## Interpret the results

Use evaluation results as a diagnostic signal:

- Review failed answers and query differences to identify ambiguous measures, missing descriptions, weak model metadata, or incomplete questions.
- Fix incorrect golden queries before treating a failure as a product issue.
- Re-run suites after semantic model or report changes.
- Compare reports over time instead of relying on one score.
- Test important scenarios in the intended end-user host before deployment because host instructions and context can change the final response.

This pattern measures whether an isolated GitHub Copilot CLI agent can use Fabric IQ to answer the authored questions. It doesn't certify the semantic model, guarantee answer correctness, or replace user acceptance testing.

## Next steps

- [Get started with the Fabric IQ MCP server](../connectors/fabric-iq-mcp.md).
- [Prepare a semantic model for AI](/power-bi/create-reports/copilot-prepare-data-ai).
- [Install Skills for Fabric](/fabric/fundamentals/skills-for-fabric-install).
