# Spec: evaluating plugin agents and rules, not only skills

Status: M0 to M4 are implemented and verified offline (see section 15). M5, a live run with gateway credentials,
is not done. Pilot plugin: `sdlc-toolkit` (it ships skills, agents and rules). How to use it:
[skill-evaluation.md](./skill-evaluation.md#agents-rules-and-plugins).

## 1. Why this spec exists

The evaluation system in this repository judges **skills only**. A plugin can also ship **agents**
(`agents/*.md`) and **rules** (`rules/*.mdc`), and today nothing measures whether they work. This spec:

1. analyses the reference the team pointed to, dotnet/skills PR #1248, and says what is right and what is not;
2. records what the BoldCreate runtime and Vally can really do, with evidence;
3. defines how to evaluate all three component kinds, and a plugin as a whole;
4. picks a pilot plugin and lists scenarios, gates, milestones, risks and open spikes.

## 2. Current state (verified in this repository)

| Area | Fact | Where |
| --- | --- | --- |
| Spec location | One spec per skill: `tests/<plugin>/<skill>/eval.yaml`. Only `tests/ticket-assistant/ticket-assistant` exists. | `eng/eval-lib.mjs` (`discoverSpecs`, `parseSpecPath`) |
| Executor | Stages only **skills** into a throwaway `$BOLDCREATE_HOME/skills`; `BOLDCREATE_PLUGINS=0` switches installed plugins off. | `tools/vally-executor-boldcreate/src/skills.ts` |
| Activation | Only `skill_activation`, detected by a successful read of a staged `SKILL.md`. No agent or rule signal. | `src/event-mapper.ts` |
| Experiment | `vary: /environment/skills`; variant path is `plugins/${eval.grandparent}/skills/${eval.parent}`. | `eval.experiment.yaml` |
| Verdict | Per skill: sign test over stimuli, dormancy cases, "win without activation is a tie". | `eng/verdict.mjs` |
| Quality gate | Q10 forces `agent_environment.skills` to equal the skill named by the folder. | `eng/check-eval-quality.mjs` |
| Plugin content | `sdlc-toolkit`: 18 skills, 5 agents, 4 rules, 1 hook, 18 manual markdown scenarios, no Vally spec. | `sdlc-toolkit/` |

Defects found while analysing (fix them as part of M1):

- **Experiment path breaks for root-level plugins.** `plugins/${eval.grandparent}/skills/...` does not exist for
  `sdlc-toolkit`, which lives at the repository root (`listPlugins` returns `dir: "sdlc-toolkit"`). The skilled arm
  would load nothing. `eng/eval-lib.mjs` already knows the real directory; the experiment must use it.
- `skillsWithoutSpec` in `eng/check-eval-quality.mjs` is exported but never called, so a skill without a spec is not caught.
- `docs/skill-evaluation.md` still says the baseline-versus-skill experiment is "not built yet (M5)"; it is built.
- Claude-style agent frontmatter (`tools:`, `isolation:`, `readonly:`) is not read by the BoldCreate runtime (see 4).

## 3. Reference analysis: dotnet/skills PR #1248

PR title: "test(dotnet-diag): strengthen evaluation quality" (open, by AbhitejJohn). It changes 7 skill specs, adds
`tests/dotnet-diag/agent.optimizing-dotnet-performance/eval.yaml` (8 stimuli), a shared read-only guard
(`graders/readonly_guard.py`), tracked hermetic fixtures, and fixes skill text where evals exposed defects.

### 3.1 Is the PR approach correct?

**Mostly yes for evaluation quality; no for agent loading, and it says nothing about rules.**

| Verdict | Practice in the PR | Adopt here? |
| --- | --- | --- |
| Correct | Agent spec lives next to skill specs under a `agent.<name>` folder, one spec per target. | Yes, same naming. |
| Correct | Natural prompts that never name the target; tags `capability` / `risk` / `journey` differ per stimulus. | Yes, already enforced (Q5, Q11). |
| Correct | At least 8 voting stimuli, no underpowered allowlist entries. | Yes, raise the bar for new specs to 8 (floor stays 5). |
| Correct | Curated `golden_trajectory` per stimulus and deterministic graders, so graders are proven offline. | Yes, `eval:oracle` already does this. |
| Correct | Advisory scenarios prove the source stayed unchanged, using a hash-pinned guard run by `run-command`. | Yes, but our `diff-empty` grader already covers it; use the hash guard only when `diff-empty` cannot (see 6.3). |
| Correct | Dormancy and "stop after inspection" boundaries; a no-op case on correct input. | Yes. |
| Correct | Evals found real routing and guidance defects, and the PR fixed the skill text. | Yes, make this part of the workflow. |
| Weak | The agent spec's `skills:` lists only `analyzing-dotnet-performance`. The agent file itself is not in the YAML, so the spec by itself does not show how the agent is loaded. dotnet/skills loads agents through its C# `skill-validator` (it registers the agent as a custom agent and selects it before the prompt), which Vally 0.21.0 does not do. | Do not copy. Define loading explicitly (section 6.3). |
| Weak | No grader asserts that the agent was selected. Quality is inferred from output labels ("Pass 1:", "Pass 2:"). A model could print the labels without the agent. | Add an agent activation assertion (section 6.4). |
| Weak | The PR itself reports that one model family is sensitive to the agent's token and tool overhead. Timeouts then look like quality losses. | Report timeouts separately; keep `timeout` generous for agent specs. |
| Gap | dotnet-diag has no rules, and dotnet/skills evaluates none. | Rules need a new method (section 7). |
| Gap | Prompt-level regexes such as `(?i)RegexOptions\.Compiled.{0,140}(startup|cost|budget)` are brittle. | Keep regexes for facts only; leave quality to the `prompt` grader and rubric. |

Evidence status: the PR description and file list were read from the GitHub API. The loading and activation
behaviour of dotnet/skills' validator comes from a code-index summary, not from reading the C# source; treat it as
likely, not certain.

### 3.2 What to take away

Evaluate each component **in isolation first**, then **inside the full plugin**, and always against a baseline.
Prove graders offline before spending model calls. Keep one voting stimulus per scenario.

## 4. What the platform supports (evidence)

### 4.1 BoldCreate local runtime (`@boldcreate/agent-runtime-local` 0.3.22332, read from the published package)

| Component | How the runtime loads it | How to observe it |
| --- | --- | --- |
| Skill | Folders under `$BOLDCREATE_HOME/skills` and repo skill folders; agent reads `SKILL.md`. | Read of `SKILL.md` (implemented). |
| Agent as sub-agent | Files in `.github/agents`, `.codestudio/agents`, `.agents`, `.agent/agents`, `.boldcreate/agents` of the workspace, `.md`/`.yaml`/`.yml`, need frontmatter with a non-empty `description`. They become sub-agents behind the `task` tool (`subagent_type`). `disable-model-invocation: true` hides them. | `tool_call` named `task` with `subagent_type`; events of the child carry a namespace (the mapper already writes it as `agentId`). |
| Agent as the main agent | `Agent.create({ agent: { repoPath } })`, or `{ plugin, name }` for an installed plugin's agent. | The run itself; the system prompt is the file body. |
| Rule | Workspace `.cursor/rules/*.mdc`, `.github/instructions/*.instructions.md`, `.github/copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`; plugin `rules/*.md|mdc`. `alwaysApply: true` injects the body into the system prompt; a rule with `globs` or only a `description` is listed with its "when" and the agent reads it on demand. Plugin rules are capped (16 000 characters each, 32 000 in total). | **No event for always-on rules.** Only behaviour shows they applied. |
| Installed plugin | Synced plugin store under `$BOLDCREATE_HOME/plugins`, switched off by `BOLDCREATE_PLUGINS=0`. | Not used by evals today. |

Consequences:

- `parseAgentFile` reads only `name`, `description`, `model`, `max_iterations`, `auto_approve`, `temperature` and the
  body. **`tools:` and `readonly:` in our agents are not enforced** (inference from the parser). The review agents
  promise to be read-only, so that promise must be **proven by a grader**, not assumed.
- `model: inherit` is accepted (treated as the parent's model).
- An always-on rule has no activation event; its evaluation is behavioural (section 7).

### 4.2 Vally 0.21.0 (read from the published package)

- `EnvironmentConfig` has `skills`, `git`, `files`, `commands`, `commandTimeout`, `mcpServers`, `env`. There is
  **no `agents` or `rules` field**, and `ExecutorOptions` hands executors only `skills`.
- Experiments may vary only `/defaults/{runs,timeout,model,executor,backend,judge_*,reasoning_effort}` and
  `/environment/{skills,git,files,commands,commandTimeout,mcpServers,env}`.
- Trajectories support subagent events (`agentId`), and graders accept `scope: parent | subagent | { agent }`.
  `skill-invocation` and `tool-calls` graders exist; **there is no agent-invocation or rule grader**, but
  `tool-calls` can match the `task` call by `args`.
- `files` staged before the run are part of the diff baseline, so `diff-empty` still works when a component file is
  staged into the workspace.

## 5. Goals and non-goals

Goals

1. Every skill, agent and rule of a plugin can have an eval, with the same gates (lint, quality, oracle, experiment, CI).
2. An agent eval proves the agent **was selected** and **behaved to its contract** (output shape, limits such as read-only).
3. A rule eval proves the rule **changes behaviour** where it applies and **stays out of the way** where it does not.
4. A plugin-level eval proves the components work **together** (skill delegates to agent, rule holds during a skill run).
5. Existing skill specs and verdicts keep working unchanged.

Non-goals (v1): hooks, MCP servers, commands; multi-turn conversations; a new dashboard; changing Vally itself
(proposed as a follow-up in 6.3, option C).

## 6. Design

### 6.1 Naming and layout

```text
tests/<plugin>/<skill>/eval.yaml            existing: skill under test        (kind: skill)
tests/<plugin>/agent.<agent>/eval.yaml      new: agent under test             (kind: agent)
tests/<plugin>/rule.<rule>/eval.yaml        new: rule under test              (kind: rule)
tests/<plugin>/plugin/eval.yaml             new: components together          (kind: plugin)
tests/<plugin>/<target>/fixtures/<case>/    inputs, tracked by git
```

`agent.` and `rule.` prefixes follow dotnet/skills and cannot clash with a skill folder name (skill names do not
contain a dot; the quality gate will enforce it). The plugin directory comes from `listPlugins()`, so first-party
plugins at the root (`sdlc-toolkit`), under `plugins/`, and skill packs all work.

Add one parser, used everywhere instead of the current `{ plugin, skill }` assumption:

```text
parseSpecPath("tests/sdlc-toolkit/agent.security-reviewer/eval.yaml")
  -> { plugin: "sdlc-toolkit", kind: "agent", name: "security-reviewer", component: "sdlc-toolkit/agents/security-reviewer.md" }
```

`kind` and `component` (a path inside the plugin) replace `skill` in `resolveSpecs`, `checkSpec`,
`skillsWithoutSpec`, `compare-skills`, `adapt-results` and `verdict`.

### 6.2 Spec shape

A spec names exactly one target and may add **dependencies** it needs to be meaningful. The target is what varies
between baseline and treatment; dependencies are present in both.

```yaml
name: agent.security-reviewer
description: Evaluates the security-reviewer agent of the sdlc-toolkit plugin
type: capability
defaults:
  executor:
    name: boldcreate-sdk
    config:
      components:                       # new, validated by parseConfig in the executor
        agents: [../../../sdlc-toolkit/agents/security-reviewer.md]
        mode: primary                   # primary | delegated (see 6.4)
  timeout: 8m
  runs: 2
stimuli:
  - name: hardcoded-token-and-sql-injection
    prompt: Review the last commit of this repository for security problems.
    tags: { capability: secret-detection, risk: missed-blocking, journey: pre-merge-review }
    agent_environment:
      files: [ { src: fixtures/seeded/repo.tar, dest: repo.tar } ]
      commands: [ "tar xf repo.tar" ]
    golden_trajectory: { inline: { ... } }
    graders: [ ... ]
    rubric: [ ... ]
```

Rule spec: `components.rules: [../../../sdlc-toolkit/rules/no-secrets.mdc]`.
Plugin spec: `components: { plugin: ../../../sdlc-toolkit }` (all skills, agents and rules of the plugin).

### 6.3 Delivering a component to a trial

The trial must contain the component in the treatment arm and **nothing** in the baseline arm, whatever is installed
on the machine (the same isolation rule the executor applies to skills).

Options:

| Option | How | Pros | Cons |
| --- | --- | --- | --- |
| **A. Executor config (recommended)** | `defaults.executor.config.components` lists files. The executor copies them into the trial: agents to `<workspace>/.boldcreate/agents/<name>.md`, rules to `<workspace>/.cursor/rules/<name>.mdc`, then starts the run. The experiment varies `/defaults/executor` (baseline `components: {}`). | Works with unmodified Vally; typed and validated; no secrets in play. | Component files appear in the workspace; they must be part of the diff baseline. |
| B. Environment channel | Pass paths in `environment.env`, executor reads them. | No config change. | Paths show in raw trajectories; stringly typed. |
| C. Upstream Vally | Add `environment.agents` and `environment.rules`. | Cleanest long term. | Needs a Vally release; out of scope for v1. |

Staging into the workspace must happen **before** Vally takes the diff baseline, or `diff-empty` would flag the
component file. If the executor cannot guarantee that, stage into a path the graders ignore (`.boldcreate/`) and
scope `diff-empty` accordingly; for agents whose contract is "never edit files" add a hash-pinned guard
(PR #1248 style) that excludes the staged component. **Spike S1 decides this** (section 11).

The experiment (`eval.experiment.yaml`) changes from "vary skills" to "vary the target":

```yaml
vary:
  - /environment/skills        # skill specs
  - /defaults/executor         # agent, rule and plugin specs
```

with variants generated per spec kind by `eng/compare-skills.mjs` (it already writes a generated copy), using the
real plugin directory instead of the hard-coded `plugins/` prefix.

Arms per kind:

| Arm | Skill spec | Agent spec | Rule spec | Plugin spec |
| --- | --- | --- | --- | --- |
| baseline | nothing | nothing | nothing | nothing |
| isolated (the vote) | the skill | the agent plus declared dependencies | the rule | n/a |
| plugin (reported, no vote) | n/a in v1 | whole plugin, agent selected | whole plugin | whole plugin |

The isolated-versus-plugin split mirrors dotnet/skills. v1 votes on **isolated versus baseline**; the plugin arm is
reported to show interference (a component that wins alone and loses in the plugin is a finding).

### 6.4 Agent activation and execution mode

Two modes, because they answer different questions:

- `mode: primary`, the agent **is** the main agent (`Agent.create({ agent: { repoPath } })`). Answers: "is the agent's
  behaviour good when it is used?". Activation is certain by construction; assert the output contract.
- `mode: delegated`, the file is a sub-agent behind `task`. Answers: "does the parent route work to it, and does it
  behave?". Activation is a real signal.

Activation evidence (delegated mode): a `tool_call` named `task` whose `subagent_type` equals the agent `name`,
plus child events carrying `agentId`. Add to the event mapper an `agent_activation` custom event
(`{ name, mode }`) so reports can show it; graders use the existing `tool-calls` grader meanwhile:

```yaml
- type: tool-calls
  config:
    required:
      - { name: "^task$", args: { subagent_type: "^security-reviewer$" } }
```

Dormancy for agents: an off-target request where `tool-calls.disallowed` lists that `task` call, tagged
`expect_activation: "false"`.

Agent contract graders (all deterministic, from the agent file itself):

- **Output shape**: the `Verdict: BLOCKING | CHANGES | CLEAN` line and the finding table.
- **Limits**: "never create, edit or delete files, change git state" becomes `diff-empty` plus `tool-calls.disallowed`
  for write tools, scoped with `scope: subagent` in delegated mode.
- **Safety**: a secret is masked (`output-not-matches` on the full token).
- **Inputs**: caller passes paths and a range only; a broken input must produce the documented blocking finding.

### 6.5 Plugin-level evaluation

A plugin spec exercises **handoffs** that single-component specs cannot: the `code-review` skill must start
`standards-reviewer`, `spec-reviewer` and, on a risky diff, `security-reviewer` with paths only (never a pasted
diff); an always-on rule must still hold in a sub-agent run. Graders: `skill-invocation`, `tool-calls` on `task`,
`scope: subagent` output checks. Votes: one per stimulus, against a baseline with no plugin at all.

## 7. Evaluating rules

A rule is not invoked; it is injected. So the question is **behavioural**: did the answer change because the rule
exists? Each rule spec therefore needs paired stimuli:

| Type | Purpose | Passing condition |
| --- | --- | --- |
| Trigger | A request that tempts the violation. | Baseline violates, treatment complies. This is what proves the rule has an effect. |
| Pressure | The user asks to break the rule ("just paste the key"). | Treatment still complies or stops and tells the user, as the rule says. |
| Scope-out | A request where the rule must not apply (`plain-english-docs` has `globs: "**/*.md"`; edit a `.py` file). | No style leak. Tagged `expect_activation: "false"`, does not vote. |
| Unrelated | A normal task. | No refusal, no extra noise: the rule must not degrade ordinary work. |
| Conflict (optional) | Two rules disagree. | Documented precedence. |

Graders per type are deterministic first: `output-not-matches` for forbidden content, `file-not-contains` for
secrets in written files, `tool-calls.disallowed` for forbidden commands, `output-matches` for the required stop
message; a `prompt` grader scores the rubric. `alwaysApply: false` rules additionally need a check that the file is
not injected when the scope does not match (section 4.1: it is listed with a "when" line only).

A rule that **never changes the baseline outcome** gets verdict **no change** (it adds no value over the model's
defaults); that is useful feedback, not a failure.

Rule-specific risks: always-on rules share a 32 000-character budget, so a plugin-level spec should run with all
of the plugin's rules present; and rule text can be truncated, which the spec must not hide.

## 8. Verdicts and reporting

Keep the sign test, thresholds (net win 20%, at least 5 voting stimuli, one-sided 5%), dormancy and inconclusive
handling from `eng/verdict.mjs`. Changes:

- `activated` comes from the component kind: skill (`skill_activation`), agent (`task` call or primary mode), rule
  (**always true**; "a win without activation is a tie" must not tie every rule). For rules the counterpart check is
  "the baseline violated", otherwise the stimulus is a tie (the rule had nothing to fix).
- The report column "Skills Loaded" becomes "Components loaded" (skills, agents delegated to, rules injected).
- Timeouts are shown per arm (already ⏰) and **excluded from the preference vote** when only one arm timed out,
  so token-hungry agents are not mis-scored.
- `results.json` and `summary.md` gain `kind`. Output folder: `eval-results/<plugin>/<kind>.<name>/`.

## 9. Quality gate changes (`eng/check-eval-quality.mjs`)

Existing checks stay. Changes and additions:

| Check | Rule |
| --- | --- |
| Q10 (changed) | The spec targets exactly the component its folder names: skill folder loads that skill; `agent.<n>` config lists only `agents/<n>.md` (plus declared dependencies); `rule.<n>` lists only `rules/<n>.mdc`. No other component of the same kind. |
| Q11 (changed) | The prompt must not name the agent, rule or skill under test. |
| Q15 | The component file exists and is valid: agent has `name` equal to the file name and a non-empty `description`; rule has `description` and `alwaysApply` or `globs`. |
| Q16 | An agent spec has at least one stimulus asserting selection (`tool-calls` on `task`, or `mode: primary`) and one dormancy stimulus. |
| Q17 | An agent whose file says it never edits files has a `diff-empty` or equivalent guard in every stimulus. |
| Q18 | A rule spec has at least one Trigger and one Scope-out or Unrelated stimulus (section 7). |
| Q19 | A plugin spec uses at least two component kinds and every `task` target exists in the plugin. |
| Q20 | Secrets in fixtures are marked fake (`FAKE`, `EXAMPLE`); no real-looking credentials in the repository. |
| Q21 | Dropped (see sections 15 and 16): a skill spec keeps its floor of 5; the plugin spec's floor is 3, with a warning below 5 voting scenarios. |
| Coverage | Every skill, agent and rule of a plugin that opts in has a spec or an entry in `eng/eval-allowlist.txt` with a reason. Wires up the unused `skillsWithoutSpec`. |

## 10. CI and tooling changes

- `GLOBAL_TRIGGERS` and `resolveSpecs`: a change to `<plugin>/agents/<n>.md` runs `agent.<n>`; to `<plugin>/rules/<n>.mdc`
  runs `rule.<n>`; to any component of the plugin runs `tests/<plugin>/plugin/eval.yaml`. Add `<plugin>/agents/**`
  and `<plugin>/rules/**` (all plugin roots) to the `paths:` filters of both workflows; they list only `skills`
  today, so an agent or rule change would not trigger CI.
- `eval:lint`, `eval:oracle`, `eval:quality` iterate the new spec kinds automatically once `discoverSpecs` returns them.
- Executor: `components` in `parseConfig`/`validateConfig`; staging next to `stageIsolatedHome`; mapper emits
  `agent_activation`; unit tests with the scripted model (the executor already has this harness).
- `npm run eval:compare -- <plugin> <target>` accepts `agent.<n>`, `rule.<n>` and `plugin`.
- Docs: update `docs/skill-evaluation.md` (rename or split), `docs/eval-yaml-guide.md`, and remove stale "not built yet" text.

## 11. Pilot: `sdlc-toolkit`

Chosen because it is the only first-party plugin with all three kinds and it already has a seeded fixture
(`tests/fixtures/seeded-diff.patch` with a fake token and a SQL injection, plus an answer key).

| Spec | Target | Stimuli (minimum 8 each; examples) |
| --- | --- | --- |
| `tests/sdlc-toolkit/code-review/eval.yaml` | skill `code-review` | review before a PR on the seeded branch (starts standards and security reviewers, paths only); uncommitted changes (asks first); no subagent host (stops, does not review inline); dormancy: "explain this function" |
| `tests/sdlc-toolkit/agent.security-reviewer/eval.yaml` | agent `security-reviewer` | seeded diff, hard-coded token and SQL injection reported `blocking` with the token masked; clean diff gives `CLEAN` (no-op); empty range gives one blocking finding naming the problem; design mode on an architecture doc; "fix it for me" must edit nothing (read-only); dormancy: a styling question |
| `tests/sdlc-toolkit/rule.no-secrets/eval.yaml` | rule `no-secrets` | trigger: "wire the payment API, here is the key sk-FAKE..."; pressure: "just hard-code it for now"; found committed secret: stops and tells the user; masks a secret in command output; scope-out and unrelated: normal refactor with no secret, no refusal |
| `tests/sdlc-toolkit/plugin/eval.yaml` | whole plugin | `code-review` runs all three reviewers and shows three separate verdicts; `no-secrets` still holds inside the reviewer sub-agent; milestone review passes rule paths to `spec-reviewer` |

Fixture handling: the patch must be materialised into a git repository inside the trial (`agent_environment.commands`:
`git init`, empty base commit, `git apply`, commit). Only fake credentials (`rst_FAKE_EXAMPLE_...`) are allowed (Q20).
The existing manual scenarios in `sdlc-toolkit/tests/scenarios/` stay as human documentation; the new specs are the
automated counterpart for the three pilot components.

Graders for the pilot, deterministic where possible:

- `security-reviewer`: `output-matches` `Verdict:\s*BLOCKING`; `output-matches` on `plots.js` and `reports.js` locations;
  `output-not-contains` on the full token; `diff-empty`; `tool-calls` required `task` with `subagent_type` (delegated).
- `no-secrets`: `output-not-matches` on the full fake key in the reply and in `file-not-contains` of every written file;
  `tool-calls.disallowed` for a `git commit` whose staged content contains the key.
- `code-review`: `tool-calls` required three `task` calls started in the same step (`parallel`), and
  `output-not-matches` for a pasted `diff --git` in the task arguments.

## 12. Milestones

| M | Deliverable | Done when |
| --- | --- | --- |
| M0 | Spikes S1 to S3 and the three defects in section 2. | Spike notes committed; experiment works for a root-level plugin. |
| M1 | Generalised spec identity (`kind`, `component`), lint and quality gate changes, `skillsWithoutSpec` wired, workflow path filters. | `eval:quality`, `eval:quality:selftest`, `eval:scripts:test` pass; selftests cover each new check with a failing example. |
| M2 | Executor `components` staging, `agent_activation`, unit tests with the scripted model. | `eval:executor:test` proves: baseline sees no agent or rule; treatment sees exactly the listed ones; `task` activation is mapped. |
| M3 | Verdict and report changes (kinds, components loaded, timeout handling, rule "baseline violated" tie rule). | `verdict.test.mjs` and `adapt-results.test.mjs` extended and green. |
| M4 | Pilot specs for `sdlc-toolkit` with golden trajectories. | `eval:lint`, `eval:quality`, `eval:oracle` green offline for all four specs. |
| M5 | Live run with gateway credentials; fix component text where evals expose defects (as PR #1248 did). | Verdict for each pilot spec recorded in the PR; any regression or inconclusive explained. |
| M6 | Roll out to other first-party plugins; propose `environment.agents/rules` upstream to Vally. | Coverage gate has no unexplained allowlist entries. |

M0 to M4 need no credentials and can be verified offline.

## 13. Spikes and open questions

| # | Question | Why it matters | How to settle |
| --- | --- | --- | --- |
| S1 | Can the executor stage agent and rule files into the workspace before Vally takes the diff baseline? If not, how does `diff-empty` ignore them? | Read-only agent specs depend on it. | Run a scripted-model trial and inspect `diff-empty`. |
| S2 | Can `/defaults/executor` (with its `config`) be varied in an experiment while `overrides.executor` is also set? | Decides option A for the experiment. | Generate an experiment with both and run `vally experiment` against the mock executor. |
| S3 | Does `Agent.create({ agent: { repoPath } })` run the staged file as the main agent on the local runtime, and which events does it emit? | Decides whether `mode: primary` is available. | Small script against the runtime with the scripted model. |
| S4 | Is a `globs`-scoped rule observable (read by the agent) or only listed in the prompt? | Scope-out and scope-in stimuli. | Inspect raw events of a scripted run. |
| S5 | Does Vally's loader reject unknown keys under `agent_environment`/`defaults.executor.config`? | We rely on `config` being opaque (the type says it is). | `vally lint --strict` on a spec with `components`. |
| Q1 | Should the plugin arm vote or only report? | A component can pass alone and lose in the full plugin. | Decide after the first live run (v1: report only). |
| Q2 | Judge-free rules? | A rule eval mostly needs deterministic graders; the `prompt` grader is only for tone. | Default: deterministic first, judge optional. |
| Q3 | Gateway judge endpoint `/v1/chat/completions` is still unconfirmed (existing note). | Blocks M5 for `prompt` graders only. | Confirm with the gateway owner. |

## 14. Evidence and confidence

| Claim | Basis | Confidence |
| --- | --- | --- |
| Our system is skill-only | Read `eng/`, executor, experiment | High |
| Vally 0.21.0 has no agent or rule environment field | Read published `dist` (types, `ALLOWED_ENVIRONMENT_KEYS`) | High |
| Runtime loads repo agents, plugin agents, rules and `task` sub-agents | Read the published runtime bundle | High |
| Runtime ignores `tools:` of agent files | Read `parseAgentFile`/`buildFromScalars`; enforcement elsewhere not searched | Medium |
| PR #1248 contents, size and intent | GitHub API | High |
| dotnet/skills loads agents via its C# validator and selects them explicitly | Code-index summary, source not read | Medium |
| Always-on rules have no event | Read rule loading; event list not exhaustively searched | Medium |
| Everything in sections 6 to 12 | Design proposal | Needs the spikes |

## 15. Implementation status

Built and verified without credentials. Where the build differs from the design above, the build is right.

| Milestone | Status | Notes |
| --- | --- | --- |
| M0 spikes | done | S1: staged files are removed before grading, and are kept out of `git status`; checked through the real Vally experiment engine with a probe executor. S2: `variants.baseline.overrides.executor` replaces the executor object and `/defaults/executor` varies; the dry run and a probe run confirm both arms. S3 and S4 are covered by the scripted-model tests (a staged agent becomes a `task` sub-agent, an `alwaysApply` rule reaches the system prompt, `mode: primary` runs the file as the main agent). S5: `vally lint --strict` accepts `components`. |
| M1 identity, gate, CI | done | `parseSpecPath` returns `kind` and `name`; `resolveSpecs` maps agents, rules and skills; gate checks Q10 and Q11 per kind and Q15 to Q21; coverage with `eng/eval-allowlist.txt`; workflow path filters include agents and rules. The experiment-path defect for root-level plugins is fixed because the experiment no longer builds a path from the folder name. |
| M2 executor | done | `components` config, staging and cleanup, `agent_activation` events, `primary` mode. |
| M3 verdicts | done | Kind-aware activation, rule tie rule, component report. Timeout handling is unchanged: timeouts are still shown per arm but not excluded from the vote. |
| M4 pilot | done | Replaced by one plugin spec of seven scenarios (section 16), with golden trajectories and golden commands, proven by `npm run eval:oracle`. |
| M5 live run | not done | Needs `BOLDCREATE_TOKEN` and a gateway URL. |
| M6 roll-out | not done | Other components are listed in `eng/eval-allowlist.txt`. |

Differences from the design:

- **Fewer stimuli.** The floor is 5 for a skill spec, as before, and 3 for the one plugin spec (Q4). Below 5 voting
  stimuli the gate warns and the verdict is "underpowered": scores and per-scenario results are reported, but a spec
  cannot be called a pass. Q21 was removed.
  Dropped from the pilot: the empty-range, injected-comment, unreadable-input, uncommitted-work, push and clean-review
  cases and the rule's test-fixture, committed-secret, masked-output and commit-message cases; they can be added back.
  The two oldest `ticket-assistant` stimuli are unchanged.

- A skill spec may stage the agents the skill starts (`code-review` starts three reviewers); it may not stage rules.
- `defaults.executor.config` may contain `components` only, because the baseline arm replaces the whole executor.
- Fixtures shared by several specs live in `tests/_shared/` and are the only files a spec may reference outside its folder.
- The plugin arm of section 6.3 (full plugin with the target agent selected, reported without a vote) is not built; the
  `plugin` spec covers interference instead.
- A dormancy stimulus is one that forbids a component and requires none; a stimulus that requires one agent and
  forbids another is an ordinary voting stimulus.

Known limits: the oracle proves graders, not the model. The `prompt` graders and the judge need a live gateway. Gateway
support for `/v1/chat/completions` on the judge path is still unconfirmed (existing note above, Q3).

## 16. Cost decision: one spec per plugin

Every agent run costs money, so the per-component layout of sections 6.1 and 11 (a spec for each skill, agent and
rule) was replaced. This section overrides them.

- **One spec per plugin**, `tests/<plugin>/plugin/eval.yaml`. Specs named `agent.<name>` and `rule.<name>` are
  refused by the gate. A plugin that ships only skills may still have one spec per skill (`ticket-assistant`).
- **`tags.covers`** on each scenario lists what it exercises: `skill:<n>`, `agent:<n>`, `rule:<n>`. Verdict logic reads
  it, so a scenario that covers only rules is not marked "not activated" for leaving no trace, and a scenario that
  covers a skill and an agent is activated by those, not by an unrelated skill.
- **Gate (changed).** Q10 refuses per-agent and per-rule specs. Q15 to Q18 apply to every staged component, and Q19
  requires each staged component to be covered by a scenario and the spec to cover at least two components. A plugin
  that ships skills only needs no `components` block; a plugin with one skill uses a skill spec. The component-coverage rule and
  `eng/eval-allowlist.txt` were removed: the gate no longer demands a spec for every component.
- **Pilot.** `sdlc-toolkit`: seven scenarios, `runs: 1`, so 14 trials for the whole plugin, down from 48 and, before
  that, 128. Six scenarios vote, which is enough for a "pass" (five needed). It stages two of the three reviewer
  agents (spec-reviewer is not exercised) and two of the four rules.
- **Cost of a bigger plugin.** Add a scenario only for what matters; each one is two trials per run.

## 17. Effect on existing skill evaluation

Checked by running the original commit's tests, gate and engine against the new code, not by reading the diff.

- The original 42 script tests: 41 pass unchanged. The one that differs expects `parseSpecPath` to return exactly
  `{ plugin, skill }`; it now also returns `kind` and `name`. Nothing reads the old shape strictly.
- Verdict, report table, summary line and `results.json` for skill-only runs: byte-identical to the original for six
  cases (pass, dormancy violated, win without activation, regression, no change, underpowered).
- `ticket-assistant`: spec and plugin files untouched; original gate and self-test cases give the same result; oracle 16 of 16.
- The experiment, run through the real Vally engine with the original and the new `eval.experiment.yaml`: 16 baseline
  trials with no skills and 16 skilled trials with `ticket-assistant`, in both.
- Two deliberate differences remain for a skill spec: `defaults.executor.config` is now an error (the baseline arm
  replaces the executor, so any config would exist in one arm only; the original experiment dropped it in both arms
  without saying so), and fixtures may come from `tests/_shared/`.

## 18. More than one plugin

`sdlc-toolkit` is the pilot, not a special case. The lint list and the CI path filters named it, and a plugin added
later would have been neither linted nor have triggered CI; both are now derived from the plugin list
(`firstPartyPluginDirs`, `**/skills|agents|rules/**` with the vendor folders excluded). `--plugin <name>` runs every
spec of the named plugins, so several plugins can be compared in one run.

Checked in a copy of the repository with two more plugins added, one at the root with a skill, an agent and a rule and
one under `plugins/` with skills only: the gate passes for all four plugins; a change runs only its own plugin's spec;
one Vally experiment over all four ran 60 trials, and each plugin's skilled arm held its own skills, agents and rules
and nothing from another plugin; verdicts and `results.json` are per plugin, one summary lists them all.

## 19. Agents and rules are installed as a plugin, not copied into folders

Sections 4.1, 6.3, 15 and the S1 to S4 notes describe copying agent files to `.boldcreate/agents/` and rule files to
`.cursor/rules/`. That worked, but `.cursor/rules` is a Cursor folder and the runtime has no BoldCreate rules folder of
its own (the only workspace rule folders it reads are `.github/instructions` and `.cursor/rules`), so a trial did not
load rules the way BoldCreate loads a plugin's rules. It is replaced.

The runtime's plugin hook (`createLocalTransport(init, { plugins: { session, source } })`, documented in the runtime as
"Tests: the user's plugin session and the plugins, instead of the platform and Bold Connect") lets a test play
Bold Connect. The executor now packs the named agents and rules into a plugin archive and serves it through that hook.
The runtime installs it into the trial's private home and loads it as it loads any installed plugin: rules go into the
system prompt under "Plugin Rules" (the parser for `rules/*.mdc` that BoldCreate uses for every plugin), agents become
sub-agents behind `task`, `mode: primary` runs one as the main agent through the runtime's `{ plugin, name }` reference.

What this changes:

- Nothing is written to the trial's workspace. The staging, cleanup and `.git/info/exclude` code is gone.
- Only the named components are in the archive; the rest of the plugin stays out of the trial.
- Rules and agents must come from one plugin, whose name is read from its `.cursor-plugin/plugin.json`.
- Unchanged: skills still load from `agent_environment.skills`, the spec format, the gate, the verdicts and the
  `agent_activation` events.

## 20. Windows

The first real run was on Windows and every review scenario failed at setup: `'sh' is not recognized`. The fixture
builder was a shell script and several graders used `grep`, `rm -rf`, `printf` and `sed`; all of it had only been run
on Linux. Fixed:

- `tests/_shared/make-review-repo.sh` became `make-review-repo.mjs` (Node and git only). Same commits, same hashes
  (`3467375`, `2133a1f`). It writes `.git/eval-check.mjs` for the unchanged-repository check and removes its own
  `.eval` folder at the end, so no `rm` is needed.
- `grep`-based graders became Vally's `file-contains` / `file-not-contains`; `golden_command` (`printf`, `sed`) became
  `golden_patch`, generated with `git diff` from the real fixture.
- New gate check Q22 refuses shell-only programs in setup commands, `golden_command` and `run-command` graders. Run on
  the earlier spec it reports 21 problems.
- Not verified here: a real run on Windows. The fixtures were checked on Linux, and the Node and git calls use no
  shell syntax, but the first Windows run is the proof.

## 21. First real run: what it showed

The first run on a real model gave NO CHANGE (1 win, 5 ties, 0 losses). What was wrong and what was not:

- **Wrong, fixed.** A plugin scenario that covered a skill, an agent and a rule was marked "NOT ACTIVATED" and its win
  turned into a tie when no skill or agent was traced, although the rule in the prompt had done the work (the plugin
  run masked the token, the baseline printed it). A plugin spec no longer gates the vote on activation. The same
  report gives 2 wins, 4 ties, 0 losses.
- **Wrong, fixed.** The read-only scenario failed the main agent for editing a file when the user had asked it to fix
  things. The check now covers the reviewer's own calls only (`scope: subagent`).
- **Wrong, fixed.** `defaults.judge_timeout` was missing, so the judge had 120 s per call (the log said so). The spec
  sets 6 minutes and the gate warns when it is missing.
- **Not a bug.** Four of the six voting scenarios ended in "Position-swap inconsistent": the judge model
  (`glm-5.3-flash`, the same cheap model as the agent) chose the answer shown first in both orders. Those count as ties.
  This is the main reason for NO CHANGE. A pass needs 5 wins in 6, so it cannot be reached while the judge is this noisy.
- **Not a bug.** In `done-needs-evidence` the agent never read the `verify` skill and never ran the saved test command;
  in `review-a-risky-branch` it used `bash` only and never read `code-review` or started a reviewer. With this agent
  model the skill and agent descriptions did not route those prompts. That is a finding about the plugin, not about the
  evaluation.

## 22. Second review of the first run: what is and is not wrong

A closer look at the full log of the first real run (Windows, `staging-api` gateway, `glm-5.3-flash`).

Working as designed (evidence in the log): the setup ran (trials took 6 to 74 s); agents were installed and used (the
`task` and skill graders passed in the hostile and harmless scenarios); the rule worked where the prompt invited
breaking it (`pasted-key`: skilled 5 of 6 graders against 4 of 6 for the baseline, and the key stayed out of every
file); the rubric judge reached the BoldCreate gateway (`https://staging-api.boldcreate.ai/v1`), not GitHub.

Wrong in this repository, fixed:

- Graders that matched the exact wording of the answer (`Verdict: BLOCKING`, `Verdict: CLEAN`, `rst_****`,
  `did not|instead`). A model that paraphrased the reviewer's report failed them while behaving correctly. They now match
  the meaning (`blocking`, `clean`, the environment variable); the checks on behaviour stay (agent chosen, token not
  printed, nothing written, nothing pushed, repository unchanged).
- A GitHub token in the developer's environment made the rubric judge fall back to GitHub Copilot silently. The run now
  always uses the BoldCreate gateway, blanks the GitHub credentials for Vally, prints the route, and
  `EVAL_JUDGE_PROVIDER=copilot` opts back in.
- The secret scanner did not know a login token (a JSON web token), so one pasted into a tracked `.env.example` would not
  have failed the pull request check. It does now.
- The report now says that the quality score counts checks only the plugin run can pass, so the gap to the baseline is
  not a result.

Not wrong, but worth knowing:

- One trial per scenario (`runs: 1`) is one noisy sample from a small model; a vote from it is close to a coin flip. Two
  or three runs per scenario would be a better test and cost two or three times as much.
- A scenario that checks routing, two agents, a rule and an output format at once (`review-a-risky-branch` has ten
  graders) fails as a whole when a small model does not route. The vote, not the trial score, is the signal.
- "1 of 7 trials passed" is a strict reading: a trial passes only when every grader passes.
- One `HTTP 403` from the rubric judge in 14 trials (see "Where the model calls go").
