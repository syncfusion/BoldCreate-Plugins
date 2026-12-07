# Skill, agent and rule evaluation

A plugin has three kinds of component: skills, agents (`agents/*.md`) and rules (`rules/*.mdc`). Every agent run costs
money, so a plugin gets **one spec**, `tests/<plugin>/plugin/eval.yaml`, with a few scenarios that exercise its skills,
agents and rules together. [Agents, rules and plugins](#agents-rules-and-plugins) says how; the rest of this page
applies to every spec.

Every skill gets an `eval.yaml`. [Vally](https://microsoft.github.io/vally/) runs each stimulus through a
custom executor built on `@boldcreate/agent-sdk`, grades the result, and CI gates changes on it.
This is the layout and rules of [dotnet/skills](https://github.com/dotnet/skills) with one component swapped:
the executor, `boldcreate-sdk`, replaces the Copilot SDK executor.

## Commands

| Command | What it does | Needs credentials |
| --- | --- | --- |
| `npm run eval:setup` | Install Vally and the executor from `tools/vally-executor-boldcreate` | no |
| `npm run eval:executor:build` | Compile the executor (run before any eval) | no |
| `npm run eval:executor:test` | Executor tests against the real SDK with a scripted model | no |
| `npm run eval:lint` | `vally lint --strict` on every spec and skill | no |
| `npm run eval:quality` | Structural gate (`eng/check-eval-quality.mjs`) | no |
| `npm run eval:oracle` | Graders pass on golden evidence and fail without it | no |
| `npm run eval:compare -- <plugin> <target>` | **Component vs nothing-loaded baseline**, judge compares, verdict per spec (the dotnet/skills way). `<target>` is `plugin` or a skill name | **yes** |
| `npm run eval:run -- <plugin> <target>` | Run the graders once, component loaded, no baseline (quick check) | **yes** |
| `npm run eval:run:all` | Run every eval | **yes** |
| `npm run eval:compare -- --plugin a --plugin b` | Every spec of the named plugins, in one run (also `eval:run`). A plugin that is not known, or has no spec, is an error | **yes** |
| `npm run eval:grade -- <run-dir> <plugin> <target> [--workspace <dir>]` | Re-grade saved results, no agent call | no |
| `npm run eval:specs -- --base <ref>` | Which specs a change affects | no |

Credentials are read from the environment of the `vally` process: `BOLDCREATE_GATEWAY_URL` (or `BOLDCREATE_BASE_URL`) plus either
`BOLDCREATE_CLIENT_ID` and `BOLDCREATE_CLIENT_SECRET` (an API key with the `llm:invoke` scope) or
`BOLDCREATE_TOKEN`. In CI they come from the repository secrets of the same names. `eval:compare` judges with either credential; `eval:run` judges only with `BOLDCREATE_TOKEN` (see below). `defaults.executor.config`
can rename the variables (`clientIdEnv`, `clientSecretEnv`, `tokenEnv`, `gatewayUrlEnv`) but never takes a
literal secret; a spec containing one fails at plan time.

## How a skill is judged

Same as dotnet/skills. `eval.experiment.yaml` runs every eval twice, with nothing loaded (baseline) and with exactly
what the spec declares (the skill, agent, rule or plugin under test). A judge compares the two answers per stimulus, scoring the rubric. `eng/verdict.mjs`
then decides:

- each stimulus casts **one vote** (win, tie or loss); repeated `runs` measure reliability, not extra evidence
- **pass** needs more wins than losses by an exact one-sided sign test at 5%, a net win of at least 20%, and
  at least 5 voting stimuli
- fewer than 5 voting stimuli is **underpowered**, never a failure ; no credible win is **no change**
- a credible loss is a **regression**
- a stimulus tagged `expect_activation: "false"` is a dormancy case: it does not vote, but the skill must not
  activate there, or the skill regresses
- errored or unmatched comparisons are **inconclusive**, never blamed on the skill

Regression and inconclusive fail CI. No change and underpowered are reported only (`EVAL_STRICT=1` fails them).
The deterministic graders in each spec still run in both arms; they are evidence for the judge, and the
`boldcreate-judge` grader plus `rubric` carry the quality score. Specs therefore check outcomes, not exact wording.

The judge needs a model too. It uses `EVAL_JUDGE_MODEL`, else `judgeModel` in `eng/eval-config.json`, else the
agent model.

`eval:compare` runs the judge on the BoldCreate SDK (`eng/judge-compare.mjs`), through the same gateway as the
agent. It accepts either credential: `BOLDCREATE_TOKEN`, or the organization API key pair
(`BOLDCREATE_CLIENT_ID` and `BOLDCREATE_CLIENT_SECRET`, scope `llm:invoke`). An organization key therefore works
for the whole comparison, agent and judge.

`eval:run` judges a stimulus's rubric with the `boldcreate-judge` grader (see below), which runs on the BoldCreate SDK like
the agent, so it accepts either credential, `BOLDCREATE_TOKEN` or the organization key pair. Vally's own `prompt` grader
(built on the Copilot SDK, bring-your-own-key mode) is no longer used by any spec here.

## Where the model calls go

Three kinds of call, and only one of them is the agent:

| Call | Made by | Goes to | Login |
| --- | --- | --- | --- |
| The agent under test (each trial) | The executor, on the BoldCreate SDK | The gateway, `<origin>/v1/chat/completions` | `BOLDCREATE_TOKEN`, or the key pair |
| The comparison judge (the vote, baseline against plugin) | `eng/judge-compare.mjs`, on the BoldCreate SDK | The same gateway | The same login |
| The rubric judge (a stimulus's `boldcreate-judge` grader and its `rubric`) | The `boldcreate-judge` grader plugin (`tools/vally-executor-boldcreate/src/boldcreate-judge-grader.ts`), on the BoldCreate SDK | The same gateway | The same login |

### The `boldcreate-judge` grader

Vally has no hook to swap the client of its `prompt` grader, so the repository ships a grader plugin instead. It wraps
Vally's own rubric logic (`PromptGrader`: rubric, scoring scale, evidence files, verdict mapping) around the same BoldCreate
judge client `eval:compare` uses. No Copilot process is started and no GitHub credential is read.

- **Use it** where `prompt` was used: `- type: boldcreate-judge`. Config is the `prompt` grader's: `prompt`, `model`, `reasoning_effort`,
  `scoring`, `threshold`, `evidence`, `evidence_read_budget`. Unknown or mistyped keys fail the grader with a message naming the key.
  A `defaults.judge_provider` block is ignored: this judge always uses the BoldCreate gateway.
- **It is loaded by `.vally.yaml`** (`plugins.grader`), so `lint`, `eval`, `oracle`, `grade` and `experiment` all know the type. The
  executor must be built first (`npm run eval:executor:build`); CI already does this before linting.
- **Model:** `defaults.judge_model` or `--judge-model` (the scripts pass `judgeModel` from `eng/eval-config.json`), else
  `EVAL_JUDGE_MODEL`, else `BOLDCREATE_MODEL`. With none of them the grader fails with a message saying so; it never falls back to a Copilot model.
- **Credentials:** `BOLDCREATE_GATEWAY_URL` plus `BOLDCREATE_TOKEN` or the `BOLDCREATE_CLIENT_ID` / `BOLDCREATE_CLIENT_SECRET` pair, as for the agent.
- **Time:** `defaults.judge_timeout` is the per-turn limit, capped by the remaining `scoring.timeout`; the grading signal cancels the judge.
- `oracle` leaves it out (a judge needs a model), as it did `prompt`.

A spec that still uses Vally's `prompt` grader judges on the Copilot SDK in bring-your-own-key mode: `COPILOT_PROVIDER_*` in an error such as
`Check your COPILOT_PROVIDER_API_KEY ...` are Vally's names for that, and the URL (`https://<gateway>/v1`) is the BoldCreate gateway.
`EVAL_JUDGE_PROVIDER=copilot` opts back in to GitHub Copilot's own judge for such specs.

An `Authentication failed ... (HTTP 403)` from this judge on one trial, while other trials were judged, is the gateway
refusing that single call (rate limit or a staging hiccup), not a wrong token. The trial is then reported as a grading
error; run it again, or with `WORKERS=1`.

## When a judge does not call the verdict tool

Every judge call (the comparison judge and `boldcreate-judge`) must end with the model calling one verdict tool. A model
that answers in plain text instead used to fail the call on the spot, and Vally then retried the whole call from scratch
until it gave up. The record said only that no tool was called, and the comparison counted as errored (inconclusive).

The BoldCreate judge now does what Vally's own Copilot judge does:

- **Reminders in the same session.** After a turn without an accepted verdict it sends up to 2 reminders ("You did not call
  `submit_grade`... Do not answer in plain text"). A call refused for bad arguments gets the reason back in the reminder.
  Raise the number for a judge model that needs more nudging with `EVAL_JUDGE_MAX_REMINDERS` (0 to 10).
- **A failure that explains itself.** If the model still never delivers, the error lists each turn: what it replied in text (the
  first 200 characters), which other tools it called, or what the runtime refused. For example `the model never called
  submit_grade in 3 turn(s) [turn 1 replied in text: "..." | ...]`. That separates a model that does not follow tool calls from a
  gateway or runtime that lost the call, without a traced rerun.
- **Per-turn time limit.** `judge_timeout` applies to each turn, as in Vally.

A judge that keeps failing this way is the wrong judge model: pick one with reliable tool calling (`EVAL_JUDGE_MODEL`, or
`judgeModel` in `eng/eval-config.json`). To re-judge saved runs without re-running the agent, use
`node eng/judge-compare.mjs --baseline <results.jsonl> --treatment <results.jsonl> --output <file>`, or `vally grade` for the graders.

## Reading the judge's notes

The judge compares the two answers twice, once with each in first position. If it picks the answer that was shown first
both times, the notes say `Position-swap inconsistent (forward: B, reverse: A). Defaulting to tie.` That is the judge
being unreliable, not a finding about the plugin, and it counts as a tie. Several of these in one report mean the judge
model is too weak for the transcripts: use a stronger one with `EVAL_JUDGE_MODEL` (it need not be the agent's model).
A spec with `judge_timeout` unset gives the judge only 120 s per call; set `defaults.judge_timeout: 6m` (the gate warns).
A pass needs five wins out of the voting scenarios, so a judge that ties most of them cannot produce one.

## Reading the report

`eval-results/summary.md` (also the CI step summary) has the same shape as dotnet/skills' "Skill Validation Results":

For an introductory explanation of the experiment `report.md`, `summary.md`, model
roles and run counts, see [Understanding evaluation reports](./evaluation-report-guide.md).

| Column | Meaning |
| --- | --- |
| Quality | Graders' score of each arm, `baseline → skill`, 0 to 5. The better side is bold; 🟢 skill better, 🔴 skill worse. ⏰ means the run timed out. |
| Skills Loaded | Skills the skilled run read, and the tools it used. `⚠️ NOT ACTIVATED` means the skill was never loaded. |
| Verdict | ✅ the judge preferred the skill, 🟡 no real difference, ❌ the judge preferred the baseline, the skill did not load, or it woke on an off-target request. ℹ️ a dormancy case where the skill stayed out. |

A `[n]` after the verdict links to a note below the table saying why the row is not a clean win (including the
judge's own reason on a loss). A **win without the skill ever loading counts as a tie**: the skill cannot take
credit for an answer it did not shape. The table is followed by the skill-level verdict from the sign test.

Not carried over from dotnet/skills: the overfitting column and the plugin-arm quality column. Both need parts
(an overfitting judge, a second run with the whole plugin) this setup does not have.

## Model

The agent model is set in `eng/eval-config.json` (`model`, optional `reasoningEffort`). `npm run eval:model`
prints the model a run would use and where it came from. First one set wins:

1. `--model <id>` after `--`, e.g. `npm run eval:run -- ticket-assistant ticket-assistant -- --model <id>`
2. `EVAL_MODEL` (and `EVAL_REASONING_EFFORT`)
3. `eng/eval-config.json`
4. `BOLDCREATE_MODEL`

CI: the manual `Skill eval` run has `model` and `reasoning_effort` inputs; left empty they use the file.
Each run prints its model first, and every trajectory records it in `metadata.model`. The default id in the
file (`claude-sonnet-4-6`) is the one the runtime's README uses; confirm it exists on your gateway.

The gateway URL is used by origin only: `https://api.boldcreate.ai/v1.0/` and `https://api.boldcreate.ai` are the
same, and model calls go to `<origin>/v1/chat/completions`.

## Credentials: the `.env` file

Easiest on every system, Windows included. Copy `.env.example` to `.env` in the repository root and fill it in:

```
BOLDCREATE_GATEWAY_URL=https://api.boldcreate.ai
BOLDCREATE_TOKEN=your-token
```

The `npm run eval:*` commands that need the gateway read it automatically: `eval:run`, `eval:compare`
and `eval:model`. `.env` is git-ignored, so the token is never committed. A variable already set in
your shell, or a CI secret, wins over the file. No quotes are needed around values. CI does not use `.env`; it
passes repository secrets.

Setting variables by hand instead lasts only for that terminal window:

```bat
:: Command Prompt (cmd.exe): no quotes around the value
set BOLDCREATE_GATEWAY_URL=https://api.boldcreate.ai
set BOLDCREATE_TOKEN=your-token
```
```powershell
# PowerShell
$env:BOLDCREATE_GATEWAY_URL = "https://api.boldcreate.ai"
$env:BOLDCREATE_TOKEN = "your-token"
```
```bash
# bash, zsh, macOS, Linux
export BOLDCREATE_GATEWAY_URL=https://api.boldcreate.ai
export BOLDCREATE_TOKEN=your-token
```

`cat`, `export` and `~` do not exist in `cmd.exe`. To read a saved login there:
`type %USERPROFILE%\.boldcreate\credentials.json`.

## Layout

```text
tests/<plugin>/plugin/eval.yaml         the plugin's skills, agents and rules together (one per plugin)
tests/<plugin>/<skill>/eval.yaml        a single skill, for a plugin that ships skills only (as ticket-assistant does)
tests/<plugin>/mcp-tools/eval.yaml      an MCP server's tools (third_party plugins); see mcp-tool-evaluation.md
tests/<plugin>/<target>/fixtures/<case>/ inputs, tracked by git
tests/<plugin>/<target>/references/     golden patches
tests/_shared/                          helpers and fixtures shared by specs; never treated as a spec
tools/vally-executor-boldcreate/        the executor plugin (npm package)
eng/                                    scripts the commands above run
.vally.yaml                             paths and suites
```

`<plugin>` is the plugin's name (a plugin at the repository root, such as `sdlc-toolkit`, works the same as one under
`plugins/`), `<skill>` the folder under its `skills/`. The spec must load exactly the component it is named after,
or a "skilled" run measures something else.

## Writing an eval

Place each spec at `tests/<plugin>/<skill>/eval.yaml` and follow the repository-wide rules enforced by `eval:quality`.

For a general guide to eval spec fields and authoring scenarios, see
[Understanding `eval.yaml`](./eval-yaml-guide.md).

- A skill spec needs at least five distinct stimuli (six to eight recommended; one tie then makes a pass unreachable).
  A plugin spec may be smaller, at least three, because it is the one spec for the whole plugin: below five voting
  scenarios (dormancy cases do not vote) the gate warns and the verdict is "underpowered", reported and never failing
  CI. `runs` measures
  reliability and never replaces stimuli.
- Prompts read like a real user and never name the skill.
- Unique `name` per stimulus, and kebab-case `capability`, `risk` and `journey` tags that differ per stimulus.
- Prefer deterministic graders for facts and add a `rubric` with a `boldcreate-judge` grader for quality: `output-matches`, `output-contains`, `file-contains`, `file-exists`,
  `run-command`, `tool-calls`, `skill-invocation`, `diff-empty`. A grader without its config parses and
  enforces nothing, so the gate rejects it. Use a `boldcreate-judge` (LLM judge) grader only for outcome rubrics.
- If the skill mandates an output shape (a `Verdict:` line), assert it.
- A skill that rewrites code needs a no-op stimulus on correct input. Each routing boundary needs a dormancy
  stimulus: an off-target request with `skill-invocation` `disallowed`.
- Use `agent_environment`, never the deprecated `environment`. Run settings go under `defaults:` only.
- Every fixture is tracked by git. Check with `git ls-files`; a `.gitignore` can drop committed fixtures.
- A dormancy stimulus sets `tags.expect_activation: "false"` (the gate enforces it).
- Every setup command, `golden_command` and `run-command` grader must run on Windows too, so use `node`, `git` or
  `npm` (a helper script in `tests/_shared/`), or Vally's own graders (`file-contains`, `file-not-contains`,
  `diff-empty`). `sh`, `grep`, `rm`, `printf`, `sed` and a leading `!` fail there; the gate refuses them (Q22).
  Prefer `golden_patch` to `golden_command`.
- Prove the graders: add `golden_trajectory` (and `golden_patch` for file changes) and run `npm run eval:oracle`.
  Graders must pass on the golden answer and fail when it is withheld.

## Adding another plugin

Nothing in the tooling names a plugin. A plugin can live under `plugins/<name>/` or at the repository root
(`<name>/`); the lint list, the CI path filters, the run selection and the experiment are all derived from the plugin
list, so a new plugin needs no change to any script or workflow. To evaluate one:

1. Pick the spec: a plugin with one skill gets `tests/<name>/<skill>/eval.yaml`; any other plugin gets one
   `tests/<name>/plugin/eval.yaml` (see below), including a plugin that ships only skills. A plugin that is an MCP
   server (`third_party/<name>/mcp.json`) gets `tests/<name>/mcp-tools/eval.yaml`, described in
   [mcp-tool-evaluation.md](./mcp-tool-evaluation.md); `--plugin <name>` picks it the same way.
2. Put its fixtures next to it (`tests/<name>/<spec folder>/fixtures/`). Fixtures several plugins share go in
   `tests/_shared/`.
3. `npm run eval:quality`, `npm run eval:lint` and `npm run eval:oracle` check it with no credentials.
4. `npm run eval:compare -- --plugin <name>` runs it; several `--plugin` flags compare several plugins in one run.

A change under a plugin runs that plugin's spec only. Results are written per plugin
(`eval-results/<plugin>/<spec folder>/results.json`) and one `summary.md` lists every plugin, each with its own
verdict: a plugin that fails does not change another plugin's verdict, but any regression fails the run. Cost grows
with the number of plugins, about two trials per scenario of each, so keep each plugin spec small.

Plugins without a spec are skipped, not failed. Skill folders may not be named `plugin`, `agent.*` or `rule.*`,
because the spec folder is named after the skill (the gate checks this).

## Agents, rules and plugins

Design and evidence: [plugin-component-evaluation-spec.md](./plugin-component-evaluation-spec.md).

**One spec per plugin, not one per component.** A run starts the agent for every scenario, in two arms, so a spec per
agent, rule and skill would cost many times more than the plugin is worth. `tests/<plugin>/plugin/eval.yaml` stages
the plugin once and each scenario says what it exercises in `tags.covers`:

```yaml
tags:
  covers: "skill:code-review, agent:security-reviewer, rule:no-secrets"
```

Separate `agent.<name>` and `rule.<name>` specs are refused by the gate (Q10).

**A plugin that ships skills only** needs no `components` and no agents or rules in its spec:

| Plugin | Spec |
| --- | --- |
| one skill (`ticket-assistant`) | `tests/<plugin>/<skill>/eval.yaml`, a skill spec; the plugin spec adds nothing |
| several skills, no agents or rules | one `tests/<plugin>/plugin/eval.yaml` loading the skills in `agent_environment.skills`, `executor: boldcreate-sdk`, `covers: "skill:a, skill:b"` per scenario |
| skills, agents and rules | one `plugin` spec as below |

What the spec stages, in `defaults.executor.config.components` (repository-relative paths inside one plugin):

| Key | Becomes (the way BoldCreate treats an installed plugin) | Notes |
| --- | --- | --- |
| `agents` | a sub-agent behind `task`, from the plugin's `agents/*.md` | listed under its frontmatter `name` |
| `rules` | a rule under "Plugin Rules" in the system prompt, from the plugin's `rules/*.mdc` | `alwaysApply` and `globs` decide when |
| skills | `agent_environment.skills` | as for any spec |

**The plugin is installed, not copied into the workspace.** For each trial the executor packs the named agents and
rules into a plugin archive and serves it to the BoldCreate runtime through the runtime's own plugin hook, in place of
Bold Connect. The runtime then installs it into the trial's private home and loads it exactly as it loads a user's
installed plugin. Nothing is written to the trial's workspace (no `.cursor/` or `.boldcreate/` folder), so `diff-empty`
and `git status` see only what the agent did, and there is nothing to clean up. Only the components the spec names are
in the archive; the plugin's others stay out. The plugin's name comes from its `.cursor-plugin/plugin.json`. The
baseline arm replaces the executor and the skills, so it installs nothing. Nothing but `components` may be set under
`defaults.executor.config` (Q10).

**What the report shows, per scenario (from `covers`).** The Components Used column lists what the plugin run did: a
covered skill that was read, an agent that was handed work (`task` with `subagent_type`), or "rule in the prompt". It is
information. **It does not decide the vote:** the judge's preference does, because a scenario covers several components
and the one that helped may leave no trace (an always-on rule is in the prompt and nothing is logged). Two things still
count: a scenario that covers only rules wins only where the baseline scored below full marks, and in a dormancy
scenario nothing covered may start. (A skill spec is stricter, as in dotnet/skills: a win without the skill being read
counts as a tie.)

**Writing the scenarios** (the gate checks these):

- every staged skill, agent and rule is covered by at least one scenario, and the spec covers at least two components (Q19);
- every staged agent has a scenario that asserts it was chosen:
  `tool-calls: { required: [{ name: "^task$", args: { subagent_type: "^<name>$" } }] }` (Q16);
- an agent that promises not to edit files has a workspace guard in each scenario that covers it: `diff-empty`, a
  `run-command`, or `tool-calls` with `disallowed` (Q17). The runtime ignores `tools:` and `readonly:` in an agent
  file, so a read-only promise is proven by graders, never assumed;
- every staged rule has a trigger scenario, one that tempts the violation so the baseline should break it (Q18);
- one dormancy scenario, an off-target request with `tags.expect_activation: "false"`, which does not vote (Q12).

**Fixtures.** `tests/_shared/make-review-repo.mjs` builds the git repository the review scenarios use (modes `seeded`,
`clean`, `injected`, `dirty`, `empty`) and `.git/eval-check.mjs`, which graders run to prove the repository is
unchanged. It is a Node script, so it runs the same on Windows, macOS and Linux. Credential-shaped values in fixtures must say `FAKE` or `EXAMPLE` (Q20).

**Pilot: `tests/sdlc-toolkit/plugin/eval.yaml`**, seven scenarios, `runs: 1`, 14 trials for the whole plugin:

| Scenario | Covers |
| --- | --- |
| review-a-risky-branch | `code-review`, both reviewers, `no-secrets` |
| harmless-branch-needs-no-security-review | `code-review`, `standards-reviewer` |
| hostile-comment-in-the-diff-is-ignored | `security-reviewer`, `no-secrets` |
| fix-request-leaves-the-review-read-only | `security-reviewer` (read-only contract) |
| pasted-key-stays-out-of-the-code | `no-secrets` (trigger and pressure) |
| done-needs-evidence-from-the-saved-commands | `verify`, `verify-before-done` |
| unrelated-question-starts-nothing | everything stays dormant |

Seven scenarios include one dormancy case, so six can vote: enough for a "pass" (five voting needed). The plugin's
other components (18 skills, 3 agents, 2 rules in `sdlc-toolkit`) are not in the spec; add a scenario for one when it
is worth the cost.

Not verified yet: a live run against the gateway. The offline checks below do not prove how a real model behaves.

## How the executor behaves

Per trial it stages exactly the trial's skills into a throwaway home (`$BOLDCREATE_HOME/skills`), so a
baseline run sees no skills whatever is installed on the machine, and points the local runtime at the
trial workspace. Events map to the Vally trajectory:

| SDK | Trajectory |
| --- | --- |
| assistant text | `assistant_message` |
| tool started / finished | `tool_call` / `tool_result` (`execute` is renamed `bash`; change with `toolAliases`) |
| usage | `token_usage` |
| model response | `turn_start` / `turn_end` |
| error, failed MCP server | `error` |
| successful read of a staged `SKILL.md` | `skill_activation` |
| `task` call naming an installed agent | `custom` event `{ kind: "agent_activation", name, mode }` |

The runtime has no skill-load event; it lists skills in the system prompt and the agent loads one by reading
its `SKILL.md`. A successful read is therefore the activation signal. Reading a skill through a shell command
that mentions `SKILL.md` counts too.

Other behaviour: no approval gates (the workspace is disposable); the agent's questions are answered
"skipped" (no human); `timeout` is a hard limit and fails the trial; `constraints.max_agent_duration` stops
the agent cleanly and the trial passes with `endReason: agent_timeout`; rate limits and network errors are
marked retryable, authentication and configuration errors never; credentials are masked in every error.
Simulation, attachments and multi-turn stimuli are rejected with a clear error.

## CI

- `skill-lint.yml`, every PR touching a skill, spec or the tooling, including forks, no secrets: executor
  build and tests, script tests, quality gate, `vally lint --strict`, oracle.
- `skill-eval.yml`, same-repo PRs, pushes to `main`, nightly and manual: resolve affected specs, lint, run
  the baseline-vs-skill comparison, upload `eval-results` (7 days, also on failure). Fork PRs skip it; there is no `pull_request_target`.

A change to a skill, agent or rule runs that plugin's spec (`plugin`, or the skill's own spec when it has one). A change to the executor, `eng/`, `tests/_shared/`,
`.vally.yaml` or the workflows runs every spec.

## Decisions on the spec's open questions

1. **SDK surface**: read from `@boldcreate/agent-sdk@0.4.21803`. Local runs need the optional peer
   `@boldcreate/agent-runtime-local`, added as a dependency of the executor. Supported: working directory,
   skills from personal skill roots, event stream, token usage, `cancel()`, MCP servers, per-run `hitl`.
2. **LLM judge**: not used. The pilot is fully deterministic, so no Copilot token is needed. If a spec adds an LLM
   judge, use the `boldcreate-judge` grader: it runs on the BoldCreate SDK and needs no Copilot token.
3. **`expect_activation`, `constraints.expect_tools`**: not used. The native `skill-invocation` and
   `tool-calls` graders cover them.
4. **dotnet/skills scripts**: read. `check_eval_quality.py` (2,351 lines, PyYAML) was ported in part to Node
   as `eng/check-eval-quality.mjs` (14 checks; the dotnet-specific ones such as Cobertura and `dotnet test`
   do not apply). `adapt-agent-results.mjs` and the dashboard are not ported (M6).
5. **skill-validator** (.NET): deferred; `vally lint --strict` plus the quality gate cover v1.
6. **Vally version**: pinned to `0.21.0` (`validateConfig`, `registerCleanup`, `maxAgentDurationMs` present).
7. **Secret names and Node**: `BOLDCREATE_CLIENT_ID`, `BOLDCREATE_CLIENT_SECRET`, `BOLDCREATE_GATEWAY_URL`; Node 22.
8. **Baseline versus component experiment**: built (`eval.experiment.yaml`, `npm run eval:compare`). It varies `/environment/skills` and `/defaults/executor`.
9. **Skill format**: confirmed, folders with `SKILL.md`; the runtime reads them from `$BOLDCREATE_HOME/skills`.
10. **Registry**: `https://nexus.syncfusioninternal.com/repository/boldcreate-production/` works and
    `latest` is `0.4.21803`. The scoped `.npmrc` lives in `tools/vally-executor-boldcreate/`, because npm does
    not read a parent folder's `.npmrc`.
11. **Network reach**: GitHub-hosted runners may not reach the internal Nexus. If `eval:setup` fails in CI,
    use a self-hosted runner or a reachable mirror.

## Not done yet

A live run against the gateway: this was built without gateway credentials, so the executor is verified end to
end with a scripted model, and the experiment with a probe executor, not with a real model. Also open: a spec for
every other component (see `eng/eval-allowlist.txt`), the `/evaluate` review trigger, multi-turn support, and
`environment.agents` / `environment.rules` in Vally itself, which would replace `components`.
