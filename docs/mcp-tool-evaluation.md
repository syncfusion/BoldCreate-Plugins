# MCP tool evaluation: design

Status: built and run against the staging gateway for six plugins (BoldDesk, Todoist, Exa, Atlassian, OneSignal, Close). All six
have ended in a clean `SAMPLED PASS` with the current code. Eleven of 57 MCP plugins have a tool spec. Not built: a check that
the gateway address matches the environment, and a model-token check before the run starts.

Skill evaluation compares a run with the skill against a run without it (see [skill-evaluation.md](skill-evaluation.md)).
Tool evaluation applies the same method to an MCP server: the baseline has no MCP server, the tool run has exactly one.
Vally merges `environment.mcpServers` by key and a `null` entry deletes a server, so an experiment can vary it
the way it varies skills today. The judge, the sign-test verdict and CI stay the same.

## What changes

- A tool spec lives at `tests/<plugin>/mcp-tools/eval.yaml` and sets top-level `tags: { target: mcp-tool, access: read-only | read-write }`. Vally rejects unknown top-level fields, so a `target:` block is not possible; `tags` is allowed.
- The experiment varies `/environment/mcpServers` instead of `/environment/skills`.
- A new verdict, `needs-auth`, is reported when sign-in is missing. It never counts as a regression.
- Graders: reuse `tool-calls`; add `tool-args` and `tool-result-ok` (fails on an auth error so it is not blamed on the tool).
- Two modes: live (real server, local and nightly) and recorded (replayed synthetic results, for pull requests).
- Fork pull requests never receive MCP credentials.

## Authentication

The model gateway and the MCP tool use separate credentials.

| Layer | Source |
| --- | --- |
| Gateway | `BOLDCREATE_TOKEN`, or the organization key pair with the `llm:invoke` scope |
| MCP tool | A For You organization key (`fyk_`) for the gateway. The gateway uses the key maker's own "For me" sign-in with the vendor |

How it works with BoldCreate Integrations (repository `boldcreate-integrations`, `docs/guides/integration.md`):

- A **For You organization key** (`fyk_`) is made in the website by an organization admin. It is bound to one
  organization, shown once, has an expiry that can be set to a date or to never, and can be revoked at once. Its permissions are `mcp:list` and `mcp:call`. `mcp:call` allows every tool, writes included, so read-only is enforced by the executor's gate, not by the key.
- The gateway calls each MCP server with the key maker's **own "For me" sign-in**. The vendor token stays inside
  BoldCreate. The eval never sees it.
- So a tool eval sends only the key, to the gateway. It does not call the vendor server directly.

Preflight, before any agent starts (`eng/connect-auth.mjs`, run by both `eval:compare` and `eval:run`). One common check serves all
57 MCP plugins, whatever their sign-in. It only verifies. It never redirects the user, never opens a sign-in, and
never waits:

1. Collect the tool specs in the run. Skill specs are ignored. If there are none, the gateway is not called.
2. Make one `tools/list` call on `<gateway>/mcp` with the key. The key is bound to one organization, and the gateway
   lists only the servers the key maker has installed under "For me", with their sign-in made.
3. Judge each plugin from that one answer:
   - Its tools are listed: it is signed in, or needs no sign-in. The evaluation may start.
   - Its server is under `unavailable` with `needs_connect`: not signed in, or the sign-in expired.
   - Its server is under `unavailable` for another reason: installed but did not answer.
   - It lists no tool of that server: not installed under "For me" (or no sign-in, which the gateway cannot tell
     apart from not installed).
4. If any plugin fails, print "Authentication required" with the reason for every failing plugin, say the evaluation
   was not started, and exit with code 3. No agent runs, nothing is spent, and no link is shown. A tool eval for one
   plugin is never started while another is blocked.

The plugin's declared `auth` (in `third_party/<plugin>/boldcreate.json`) only changes the wording and whether a
sign-in is required:

| Declared `auth` | Plugins | What the check requires | Error wording |
| --- | --- | --- | --- |
| `oauth` (OAuth 2.0, dynamic client registration or a set client) | 46 | Connected under "For me" | "is not signed in" (adds "and no API key is set" when an API key is also allowed) |
| `header`, `bearer`, `basic-api-token` | 4 | An API key or secret stored for the server | "has no API key or secret set" |
| `none` | 7 | Installed only | "not installed" |

The gateway answers `not_connected` for a missing OAuth sign-in and for a missing API key in the same way, so one
call covers all three types. The check cannot tell which a user did wrong beyond the plugin's declared type.

| Gateway answer | Reason shown |
| --- | --- |
| 401 | The organization key is expired, revoked or wrong |
| No key or gateway address set | The check cannot run |

The user fixes it outside this tool (installing and signing in happen in the website) and starts the evaluation
again. Network errors, rate limits and gateway errors stop the run with their own message, not a verdict.

A plugin that ships several servers (`google-cloud-agent-platform` has nine) needs one tool spec per server, because a
tool spec declares exactly one. Each spec is checked on its own server.

### Rotating the key

The organization key can be made with an expiry date or without one. Nothing in this repository tracks the date, so
keep it where your team tracks credentials. An expired key is rejected by the gateway and stops the run as
"key-rejected"; nothing starts. A key without an expiry should be rotated on a schedule you choose and revoked at once
if it leaks.

Rotation, for each environment (dev and prod separately):

1. With the sandbox account that owns the key, make a new For You organization key in the website. Choose an
   expiry; note the date.
2. Update the Environment secret `BOLDCREATE_INTEGRATIONS_API_KEY`. Local `.env` files likewise.
3. Run the plugin's tool eval once by hand (`workflow_dispatch`, choose the environment) and check the preflight passes.
4. Revoke the old key in the website.
5. Never paste a key in chat, a ticket or a commit. If one leaks, revoke it first, then rotate.

Expiry and rotation: the vendor token is refreshed by BoldCreate. If the refresh fails, the gateway reports
`needs_reauth`, which the preflight shows as `needs_connect`, and mid-run the tool result carries "Connect it
again". A rotated or revoked key is a new secret; no code changes.

The key is also the model credential question: `eval:compare` runs the agent and the judge on the BoldCreate SDK
with `BOLDCREATE_TOKEN` or the client id and secret pair. The For You key is only for MCP tool calls.

Note on keys: a `fyk_` key "uses OAuth tokens of its maker". A key made by one person runs the eval with that
person's connections. Use a key made by a sandbox account, never a real person's.

## Environments

Two GitHub Environments, `dev` and `prod`, each holding its own `BOLDCREATE_INTEGRATIONS_URL` and
`BOLDCREATE_INTEGRATIONS_API_KEY`. Pull requests, pushes and the nightly run use `dev`. Only a manual run
(`workflow_dispatch`, input `environment`) can choose `prod`. A run reads only its own environment's secrets, the job
summary and the log name the environment, and the log names the gateway host (never the key).

One-time setup in the repository settings: create both environments, add the two secrets to each (a dev key from a
dev sandbox account, a prod key from a prod sandbox account), and give `prod` required reviewers. Remove the
repository-level copies of the two secrets so a missing environment secret fails instead of falling back.
Model credentials (`BOLDCREATE_TOKEN` and the others) stay repository-level.

## Built so far

`defaults.executor.config.mcpGateway` names two environment variables. The spec holds names only:

```yaml
defaults:
  executor:
    name: boldcreate-sdk
    config:
      mcpGateway:
        urlEnv: BOLDCREATE_INTEGRATIONS_URL
        keyEnv: BOLDCREATE_INTEGRATIONS_API_KEY
```

At the start of a trial the executor rewrites each remote MCP server to `<gateway>/<server>/mcp` and adds
`Authorization: Bearer <key>`. A key written in the spec is rejected. A missing key or address fails the trial with
"Authentication required" and no retry. The key is added to the values masked in every error. The baseline arm has
no server, so nothing is rewritten there.

`mcpCredentials` (a vendor token read from a named variable, sent to the vendor directly) still exists for a server
that is not behind the gateway. A spec uses one of the two, not both.

## Quality-gate rules for tool specs

`npm run eval:quality` applies these to `tests/<plugin>/mcp-tools/eval.yaml` instead of the skill rules Q10 and Q11.
The other rules (fixtures, stimuli count, tags, graders) still apply.

| Rule | Checks |
| --- | --- |
| T1 | `tags.target` is `mcp-tool`, `tags.access` is set, and `third_party/<plugin>/mcp.json` exists |
| T2 | Exactly one server is declared at spec level, and its URL matches `mcp.json` |
| T3 | No skills are loaded and no literal credential appears in headers, env, args or URL query |
| T4 | At least one `tool-calls` grader |
| T5 | A dormancy stimulus (`tool-calls` with `disallowed` only) sets `tags.expect_activation: "false"` |
| T6 | `mcpCredentials` names the declared server and holds an environment-variable name |

A change to `third_party/<plugin>/mcp.json` selects that plugin's tool spec in `npm run eval:specs`.

## Experiment and verdict

`npm run eval:compare` splits the chosen specs by kind. Skill specs run under `eval.experiment.yaml`. Tool specs
(`tests/<plugin>/mcp-tools/eval.yaml`) run under `eval.tools.experiment.yaml`, where the baseline arm deletes the
MCP server (`mcpServers: null`) and the other arm keeps the spec's one server. Both arms are still named `baseline`
and `skilled`, because the adapter and verdict code read those names.

The baseline has no MCP server, so it cannot reach a user's own data and loses by default on such questions. Every
report that includes a tool evaluation says so under the verdict table: a win shows the tool was used and helped,
not that it beat an agent holding the same data. Read the Tools column and the judge's notes beside the votes.
This is a note only; the verdict arithmetic is unchanged.

The verdict code is shared. For a tool eval:

- The tool counts as activated in a stimulus when the agent called a tool named `mcp__<server>__<tool>`. A win
  where the tool was never called counts as a tie, as it does for a skill that never loaded.
- A dormancy stimulus fails the eval if the tool was called there.
- `needs-auth` is the verdict when a tool-arm trial could not sign in: the executor's "Authentication required"
  error, or a failed tool result that reads like a 401 or 403. It fails the exit code and is never a pass.
  The match is on message text, so a vendor that words its auth error differently shows up as an ordinary
  failed tool until its wording is added.
- A baseline arm has no server, so `mcpCredentials` skips a server that the trial does not declare.

## Pilot: Todoist

`tests/todoist/mcp-tools/eval.yaml` has six read-only stimuli (tasks due today, overdue, list projects, search by
word, completed last week, inbox overview) and one dormancy stimulus (a coding question that must not call Todoist).
Every read stimulus forbids the write tools (`add_tasks`, `update_tasks`, `complete_tasks`, `delete_object` and
others), so a run that changes data fails.

Proven offline: the quality gate, `vally lint --strict`, and `npm run eval:oracle` (graders pass on the golden
trajectory and fail without it). Not proven: any live behaviour, including the gateway's real answers (the preflight is tested against a fake that uses the documented response shapes). The golden answers are synthetic.

To run it live, use a sandbox BoldCreate account: install Todoist under For me, connect it to a sandbox Todoist
account, and make a For You key. Then:

```
BOLDCREATE_INTEGRATIONS_URL=<gateway address> BOLDCREATE_INTEGRATIONS_API_KEY=<fyk_ key> \
npm run eval:compare -- --spec tests/todoist/mcp-tools/eval.yaml
```

In CI, add the repository secrets `BOLDCREATE_INTEGRATIONS_URL` and `BOLDCREATE_INTEGRATIONS_API_KEY`. Until they
exist, or while Todoist is not authenticated, the evaluation stops before any agent runs.
Fork pull requests never get the secrets.

## Pilot: BoldDesk

`tests/bolddesk/mcp-tools/eval.yaml` has six read-only stimuli (open tickets, who am I, ticket statuses, knowledge base
search, find an agent, list time entries) and one dormancy stimulus (a coding question). Tool names come from
BoldDesk's tool reference (https://developer.bolddesk.com/mcp-server/3). All 13 BoldDesk tools that create or change
data are forbidden in every stimulus: `create_ticket`, `update_ticket`, `update_ticket_status`, `add_ticket_message`,
`create_ticket_link`, `create_ticket_web_link`, `create_activity`, `update_activity`, `create_activity_comments`,
`create_approval_request`, `submit_approval_response`, `add_worklog` and `create_kb_article`.

The server address in the spec is `https://${BOLDDESK_HOST=example.bolddesk.com}/mcp`. The default exists only so the
spec is valid; the quality gate treats it as the same address as `${BOLDDESK_HOST}` in `mcp.json`. A run never uses
it: the executor sends the call to the gateway, and the host comes from the BoldDesk host set when the plugin was
installed under "For me". Without that host the install is incomplete and the check reports it as not authenticated.

Proven offline: the quality gate, `vally lint --strict`, `eval:oracle`, and the preflight against a fake gateway.
Not proven: the tool names against a live server, and any live run. Use a test BoldDesk account.

## Sampling

A server can list dozens or hundreds of tools, so a prompt for each would cost too much. `eval:compare` and `eval:run`
run a random sample of read-only tools per plugin instead (`eng/sample-tools.mjs`):

1. The sign-in check lists the server's tools at the address the run will use.
2. Each tool is classed read-only from the server's own `readOnlyHint` (`destructiveHint` or `readOnlyHint: false` means
   not read-only). With no hint the name decides, conservatively: a read verb (`get`, `list`, `search`, `find`, ...) and
   no write verb anywhere. Anything unclear is not read-only. A tool the spec forbids under `disallowed` is never read-only.
3. A spec stimulus is testable when every tool it requires is listed and read-only. `EVAL_TOOL_SAMPLE` of them
   are picked at random (default 1, or `all` for no sampling). The off-target request always runs.
4. The sampled copy of the spec is written to `.eval-sample/` for the run and removed afterwards. The report says
   `sampled 1 of N testable read-only tools` and names the pick, so a run is never mistaken for full coverage.
5. The log says how many read-only tools were classed by the server's own hint and how many by name only, so the first live run shows which servers set `readOnlyHint`. The log also lists the read-only tools the server has that no stimulus requires (`not covered by any stimulus`). That
   costs no model tokens and shows where to add a stimulus. Only tools with a stimulus can ever be sampled.
6. If no read-only tool can be tested, the run stops (exit 4) with a reason. A write tool is never used as a fallback.

The verdict for a sampled run is `sampled-pass`: the tool was called, none of its calls failed, the judge did not prefer
the baseline and the tool stayed out of the off-target request. That is a smoke check, not a sign test (one stimulus
cannot support one), and it is not counted as a pass for coverage. The pick is random, so two runs of the same commit
can test different tools; the pick is printed so a failure can be reproduced with `EVAL_TOOL_SAMPLE=all`.

Hiding the other tools: the runtime sends the model the schema of every tool a server lists, which for a server with
hundreds of tools is most of the prompt. So each sampled stimulus carries the tag `allow_tools` (the read-only tools
it needs), and the executor starts a small loopback proxy (`tools/vally-executor-boldcreate/src/tool-filter-proxy.ts`)
in front of the server. The model is offered only those tools, and a call to any other is refused before it reaches
the server and reported in the log. The agent holds a random one-use token for the proxy; the organization key stays
inside the executor and goes only to the real server. Tested against a real 40-tool HTTP server: the model is offered 1
tool schema instead of 40. The off-target request sees the same tools, so "stay out of the tool" is still tested with the
tool in reach. A run with no sample (`EVAL_TOOL_SAMPLE=all`) is not filtered.

The proxy talks to the real server the way the sign-in check does: one plain JSON-RPC POST per call, retried on a network error or 5xx, with no `initialize` handshake and no session. The staging gateway refused a full MCP client handshake from the proxy on the first live compare run, so the proxy no longer makes one. The proxy checks the server before the agent starts. If the server does not answer, or lists none of the sampled tools,
the run goes on with every tool visible (more tokens, never a failed stimulus) and the log prints
`could not filter the tools of '<server>'`. It does not go on with every tool callable: only the sampled tools may be called,
so a write tool missing from the spec's `disallowed` list is still refused before it reaches the server. The write gate still applies. The proxy also removes reference loops from the schemas it passes on: some providers (Google's) refuse a schema in which a
required property leads back to its own definition, as the nested `and` / `not` filters of Close's `list_objects` do
(`400 ... ref loops are only supported ...`). Only the loop-closing reference is replaced, by a plain object; the call is
passed on unchanged. This applies to sampled stimuli only: a run with `EVAL_TOOL_SAMPLE=all`, or with
`EVAL_TOOL_FILTER=off`, sends the server's schemas as they are. `EVAL_TOOL_FILTER=off` turns the proxy off
altogether if it misbehaves against a real server. The first live run should confirm the log shows no such warning.

## A failed tool call

A sampled run is a `regression` when a call to the sampled tool failed and was not made good afterwards. The model often
sends a bad argument, is told what is wrong (`Tool call schema validation error ... lead_ids: must not have fewer than 1
items`) and calls again. If the same tool then succeeds in the same trial, the first failure is a recovered call and
does not count. It counts when the tool's last call failed or the tool never worked. Another tool's success, or another
trial's, does not make a failure good.

The verdict reason ends with what the server or the runtime answered, for example `mcp__close__find_leads: Invalid field
'sort'`. `npm run eval:failures -- <run folder>` lists every failed call of a saved run, recovered or not, with its arm,
prompt, trial and the full answer. A schema validation error comes from the runtime's own check of the arguments, before
the call reaches the server; an error from the server itself means the server or the key.

## After a `git pull`

The executor runs from its compiled `dist/` folder, so a change to its source does nothing until it is built again
(`npm run eval:executor:build`). The preflight now stops the run when the source is newer than the build, and says so. The
run also prints `NOTE: ... removed N reference loop(s) from the tool schemas` when the proxy cleaned a schema the model
provider would have refused (Close), so a run shows whether that fix was active.

## Where CI runs

`skill-eval.yml` selects the GitHub Environment (`dev` or `prod`) with `environment:`, and the gateway address and key come
from that environment's secrets. This is a GitHub feature. Gitea Actions ignores `jobs.<job_id>.environment`
([compared to GitHub Actions](https://docs.gitea.com/usage/actions/comparison/)), so on a Gitea runner:

- the secrets are read from the repository's own secrets, not from an environment, so keep
  `BOLDCREATE_INTEGRATIONS_URL` and `BOLDCREATE_INTEGRATIONS_API_KEY` there;
- choosing `prod` in a manual run uses the same secrets as `dev`, and only the log label changes;
- there are no required reviewers on `prod`.

Do not delete the repository-level secrets on a Gitea runner. Whether a given server runs these workflows, and which host
that is, is not recorded in this repository.

## Tool specs that have not been run live

Eleven plugins have a tool spec. Six have been run against the staging gateway: BoldDesk, Todoist, Exa, Atlassian,
OneSignal and Close. The specs for AWS Knowledge, DeepWiki, Firecrawl, FreshBooks and GitHub pass the offline checks
(`eval:quality`, `eval:lint`) but their tool names have not been checked against a live server, and each needs its plugin
installed and signed in under "For me" for the sandbox account. A change to `eng/`, `tests/_shared/` or the executor runs
every spec, so these five run on the first such pull request: run each once with `npm run eval:compare -- <plugin> mcp-tools`
first. A wrong tool name stops the run before any model call (`spec-stale`) and names the tool.

## What a sampled verdict needs

A sampled prompt fails (`regression`) when the baseline won most of its judged trials. With two trials per prompt, one
loss next to a tie or a win is judge noise: it is a `sampled-pass`, and the reason says how many trials preferred the
baseline. A prompt with one judged trial that the baseline won is a regression, since that is all of its trials. A tool
call that failed, or the tool being used on the off-target request, is a regression whatever the judge said.

## Judge time limit

The comparison judge stops a trial after 120 s unless told otherwise. `eng/adapt-results.mjs` now passes the spec's
`defaults.judge_timeout` (the tool specs set `6m`) to the judge, and Vally scales its overall judging deadline with it.
Before this, the setting was read by nobody and a slow judge ended as `inconclusive`.

## "The conversation is too long for the model"

The most likely cause is that the judge loaded the MCP servers from the developer's own `~/.boldcreate/mcp.json`: the
runtime reads that file unless told otherwise, so every tool schema of every server on the machine reached the judge,
which only needs to read evidence files and call one verdict tool. A provider can also refuse one of those schemas
(`400 ... ref loops are only supported ...`). The judge now runs in an empty home folder with plugins off, as the agent trials do, so no skill, plugin, MCP server or
setting of the machine reaches it. If the error still appears, use `npm run eval:size` below.

This judge error is raised by the runtime when the model refuses a request as too large and there is nothing older to
summarize. The runtime assumes a 128k-token window and starts summarizing at 70% of it. `npm run eval:size -- <run folder>`
shows how large each transcript the judge reads is. If every transcript is small, the model's real window is smaller than
assumed: set `BOLDCREATE_MAX_INPUT_TOKENS` (at least 8000) to the model's real limit so summarizing starts earlier, or
choose another judge model with `EVAL_JUDGE_MODEL`.

## Tokens and time

`npm run eval:usage` sums the tokens (input, output, cached), model calls, tool calls and trial time from the saved runs
under `vally-results/` and `eval-results/`. Pass a run folder to see one run. A comparison run (a folder with `baseline/` and `skilled/`) is shown as a small table of both arms with the change in tokens, calls and time; this is how you see what the MCP server or skill cost against no server. It counts the agent trials only; the
comparison judge, the model-token check and the sign-in check are not in those files.

## Adding a plugin

A plugin with `third_party/<plugin>/mcp.json` must also have `tests/<plugin>/mcp-tools/eval.yaml`. `validate.yml`
runs `npm run eval:coverage` and fails the pull request when one is missing, so a plugin never ships unevaluated.
Before a new plugin can be evaluated, also: declare its `auth` in `third_party/<plugin>/boldcreate.json`, install it
under "For me" in the dev and prod sandbox accounts and sign in, and list every write tool under `disallowed`.
A plugin with several servers needs one spec per server.

## Tool specs written so far

Eleven plugins have a read-only tool spec at `tests/<plugin>/mcp-tools/eval.yaml`. Each has six read-only requests
and one coding request that must not touch the plugin. A run executes a sample of them, see Sampling. Every request forbids the plugin's write tools.

| Plugin | Sign-in | Forbidden in every request |
| --- | --- | --- |
| aws-knowledge, deepwiki | none | nothing to forbid, all tools read |
| exa | OAuth | `agent_run` (metered research run) |
| firecrawl | OAuth | interact, monitors, save_skill, feedback, agent, crawl |
| github | OAuth | the 18 tools that create or change data |
| close | OAuth | `submit_feedback`, `propose_voice_agent_update` |
| freshbooks | OAuth | nothing to forbid, all tools read |
| atlassian | OAuth | Jira and Confluence create and edit tools, `executeWrite`, `executeDestructive` |
| onesignal | OAuth | every tool starting with a write verb, including `send_message` |
| todoist, bolddesk | OAuth | the write tools (see the pilot sections) |

Tool names were read from the tool lists available when the specs were written, or from the vendor's reference for
BoldDesk. They have not been checked against the live gateway. A wrong name makes that request fail its tool check;
it never passes by accident. Check the first live run's tool names before trusting a verdict.

A plugin with several servers (`google-cloud-agent-platform` has nine) needs one spec per server.

## Reading a tool run that was not signed in

Without the check, a plugin that is not signed in still produces results, and they are misleading. The agent calls the
tool, gets "This server needs you to sign in", and says so. The `tool-calls` check passes because the tool was
called, and the judge may still pass a careful answer. Two runs of the BoldDesk spec showed it: one scored 7/7 with
no sign-in check, and the next scored 2/7 with the real cause (`This server needs you to sign in`) in the judge's
notes. Both `eval:run` and `eval:compare` now stop before any agent runs when a plugin is not signed in.

If a result mentions "needs you to sign in", "authentication error" or a connect link, treat it as not signed in,
not as a failing tool.

## Security rules

- No secret in specs, fixtures, logs, trajectories or commits; only variable names.
- Read-only is enforced before the call, not only graded after it. The executor reads the `disallowed` list of each
  stimulus's `tool-calls` graders (exact names or expressions) and puts every MCP call behind a gate. A call to a
  forbidden tool is refused before it reaches the server, the agent is told "read-only evaluation", and the run log
  prints `WARNING: <stimulus>: write tool(s) refused, read-only evaluation: <tools>`. The attempt stays in the
  trajectory, so the `tool-calls` grader still fails that stimulus. Only MCP tools are gated, and a spec with no
  `disallowed` list is not gated at all, so list every write tool. Read-write needs a sandbox account.
- Treat tool output as untrusted; graders and the judge must not follow instructions found in it.
- Results are redacted before upload (`npm run eval:scan -- <dir>`, run by `skill-eval.yml`): exact values of credential variables, `fyk_` keys, bearer tokens and common token shapes. A leftover fails the job. Vendor data in trajectories is not detected; keep retention short and use sandbox accounts.

## Plan

1. Spec shape and quality-gate rules (done).
2. Executor credentials (done) and the read-only gate (done, tested against a real stdio MCP server).
3. Experiment and `needs-auth` verdict (done); tool graders `tool-args` and `tool-result-ok` (not done).
4. Recorded mode and one read-only pilot plugin.
5. Authentication check (done, against a fake gateway). It only verifies and stops; no sign-in or redirect.
6. UI: type selector, credentials panel, tool-call view.
7. CI: nightly live run, secret scan, roll-out.
