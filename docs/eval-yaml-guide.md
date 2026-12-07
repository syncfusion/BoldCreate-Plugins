# Understanding `eval.yaml`

This guide explains the common fields used to write Vally evaluation specs in this
repository. It is not tied to one plugin or skill. Vally supports additional
configuration; use `vally lint --strict` to validate fields and grader settings
for a specific spec. For the full Vally pipeline and options, see its
[How It Works](https://microsoft.github.io/vally/concepts/how-it-works/),
[grader catalog](https://microsoft.github.io/vally/reference/graders/), and
[scoring guide](https://microsoft.github.io/vally/concepts/scoring/).

## What the file does

An eval spec tells Vally:

1. What executor and agent environment to use.
2. Which user scenarios to test and what files each scenario needs.
3. How to grade each answer.
4. How many times to repeat each scenario.

When this repository's comparison experiment is used, each scenario runs in two
variants: a baseline without the skill and a skilled run with the skill. See
[Understanding evaluation reports](./evaluation-report-guide.md) for what happens
to those results.

## Top-level fields

| Field | Meaning |
| --- | --- |
| `name` | Short identifier for this evaluation. |
| `description` | Human-readable purpose of the evaluation. |
| `type` | Evaluation category, such as `capability`. Accepted values depend on the Vally schema and repository checks. |
| `defaults` | Default run settings. Keep execution settings here rather than at the top level or on individual stimuli. |
| `defaults.executor.name` | Executor plugin used to run the agent. This repository's evals use `boldcreate-sdk`. |
| `defaults.executor.config.components` | Agents and rules a plugin spec stages: `agents` and `rules` are repository-relative paths inside the plugin; each agent is a sub-agent behind `task`. The baseline arm gets none of them. Nothing else may be set under `config`. Each stimulus says what it exercises in `tags.covers`. See [skill-evaluation.md](./skill-evaluation.md#agents-rules-and-plugins). |
| `defaults.timeout` | Maximum time allowed for one agent run. Choose a limit that fits the task. |
| `defaults.runs` | Number of repeated runs for each stimulus in each experiment variant. Repeats measure consistency; they do not add more distinct scenarios. |
| `agent_environment` | Environment shared by the eval, such as the skill or other agent context. |
| `agent_environment.skills` | Skill folder or folders to load for a skill-enabled run. A baseline-versus-skill experiment controls which skills are present in each variant. |
| `scoring.threshold` | Required grader score from 0 to 1. A value of `1` requires a perfect grader score for a trial to pass. |
| `stimuli` | List of test scenarios. Each list item is one scenario. |

## Fields inside a stimulus

| Field | Meaning |
| --- | --- |
| `name` | Unique scenario ID. Use a stable, readable name; repository conventions prefer kebab-case. |
| `prompt` | The realistic user message sent to the agent. Do not name or instruct the agent to use the skill being evaluated. |
| `tags` | Labels for organizing and analyzing scenarios. For `capability` evals in this repository, include `capability`, `risk` and `journey` in lowercase kebab-case. |
| `tags.expect_activation` | Optional routing expectation. `"false"` marks an off-target scenario where the skill must stay inactive. |
| `agent_environment` | Optional environment specific to this scenario; it can provide fixture files and other supported context. |
| `graders` | Checks applied to the agent's response or actions. |
| `rubric` | Optional list of non-empty, plain-language quality expectations, typically used by a `prompt` grader. Describe outcomes, not use of the skill. |
| `golden_trajectory` | Optional reference conversation for checking the graders with the oracle command. It is not an exact response the live agent must copy. |
| `golden_patch` | Optional reference patch when the scenario evaluates file changes. |

### Fixture-file fields

Each entry under `agent_environment.files` has:

| Field | Meaning |
| --- | --- |
| `src` | Input fixture path relative to the eval folder. |
| `dest` | Destination path for that file in the temporary agent workspace. |

This lets a test provide known inputs without changing the user's actual workspace.

### Graders and their configuration

Each grader has a `type`. Add `config` keys required by that grader:

| Grader | Common configuration | What it checks |
| --- | --- | --- |
| `output-matches`, `output-not-matches` | `config.pattern` | Whether the response matches or avoids a regular expression. |
| `output-contains`, `output-not-contains` | `config.substring` | Whether the response contains or avoids literal text. |
| `transcript-matches`, `transcript-contains` | `config.pattern` or `config.substring` | Whether the conversation transcript matches or contains text. |
| `file-exists`, `file-not-exists` | `config.path` | Whether a workspace file exists or does not exist. |
| `file-contains`, `file-not-contains` | `config.path`, `config.value` | Whether a workspace file contains or avoids text. |
| `file-matches`, `file-not-matches` | `config.path`, `config.pattern` | Whether a workspace file matches or avoids a regular expression. |
| `run-command` | `config.command` | Runs a command in the scenario workspace and checks its result. |
| `tool-calls` | One or more of `required`, `disallowed`, `sequence`, `parallel` | Checks which tools were called and, if specified, their order or grouping. |
| `skill-invocation` | `required` or `disallowed` | Checks whether a skill was activated or stayed inactive. |
| `diff-empty` | None | Checks that the agent made no workspace changes. |
| `diff-contains`, `diff-not-contains` | Grader-specific | Checks changed files for expected or forbidden content. |
| `boldcreate-judge` | The stimulus's `rubric` | A model judge, run on the BoldCreate SDK (this repository's grader plugin, loaded from `.vally.yaml`; use it instead of Vally's Copilot-based `prompt`), assesses qualities that are difficult to check with exact rules. |

The exact configuration supported by each grader is defined by Vally. See the
[grader catalog](https://microsoft.github.io/vally/reference/graders/) for the
complete list and each grader's options. The [`prompt` grader reference](https://microsoft.github.io/vally/reference/graders/prompt/)
explains its rubric and judge settings. Missing required config can make a grader
ineffective or cause lint/quality checks to fail.

Use deterministic graders for exact facts and side effects. Use `boldcreate-judge` with a
specific rubric for qualitative outcomes. Regexes check wording, so overly strict
patterns can fail good answers that use different words.

## Reference trajectories

When a reference conversation is useful, `golden_trajectory.inline` keeps it
directly in the YAML:

The [trajectory format reference](https://microsoft.github.io/vally/reference/trajectory-format/)
describes the full structure.

| Field | Meaning |
| --- | --- |
| `schema_version` | Format version for the trajectory, here `ATIF-v1.6`. |
| `session_id` | Identifier for the reference conversation. |
| `agent.name` | Name for the reference agent, here `reference`. |
| `agent.version` | Version label for that reference agent. |
| `agent.model_name` | Label for the reference model; it is metadata, not the model used for the live eval. |
| `steps` | Ordered messages in the reference conversation. |
| `steps[].step_id` | Order number for a message. |
| `steps[].source` | Who sent the message, such as `user` or `agent`. |
| `steps[].message` | Message text for that step. |

The oracle check uses this reference to make sure the graders accept good evidence
and reject answers when that evidence is removed. During a normal eval run, the
agent responds to the scenario prompt and fixture instead.

## Writing a useful eval

1. Cover distinct user scenarios and important routing boundaries, not just repeated
   versions of the same prompt. This repository recommends six to eight scenarios
   and requires at least five for a skill spec. A plugin spec needs at least three, and five that can vote before it can pass.
2. Write each `prompt` the way a real user would ask. Keep expected outcomes in the
   graders and rubric rather than telling the agent how to perform the test.
3. Use fixtures only when the scenario needs concrete input. Keep fixtures
   tracked and inside the eval's folder.
4. Add deterministic graders for required facts, output shape, tool behavior or
   file side effects. Add a concise rubric for quality that is not easy to assert
   deterministically.
5. Add a dormancy scenario when the skill has a routing boundary. Mark it with
   `tags.expect_activation: "false"` and ensure its graders check that the skill
   did not activate.
6. Add a golden reference when needed and run the oracle command to check that
   graders accept good evidence and reject missing evidence.
7. Run `npm run eval:lint` and `npm run eval:quality` before a live comparison.

Repository-specific rules are checked by `eng/check-eval-quality.mjs`; Vally's
strict linter checks the spec itself. Together they catch structural mistakes,
but people still need to decide whether the scenarios represent the behavior the
skill should handle.
