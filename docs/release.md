# Protecting and releasing the marketplace

The marketplace is served from `development`. Every change a user's agent receives (skill text, MCP server URLs, hooks) reaches them through that branch, so what may land there is controlled by the files in this repo and by Gitea settings. The files alone enforce nothing: if Gitea Actions is disabled or the settings below are missing, any PR can merge with red or missing checks.

## In the repo

| Control | Where |
| --- | --- |
| Push validation on the served branch | `.github/workflows/validate.yml` and `skill-eval.yml` trigger on `push` to `development` (`eng/check-workflows.test.mjs` keeps it that way). |
| `skill-lint` reports on every PR | No path filter; its first step ends the job green when no lint path changed. |
| Vendor content gate | `node eng/check-content.mjs` in `validate.yml`: hidden Unicode in every tracked text file, and pipe-to-shell installs in skills, agents, rules and hooks. Accepted exceptions live in `eng/content-allowlist.json`, each with a reason. |
| Code owners | `.gitea/CODEOWNERS` (Go regex) assigns `mcp.json`, `hooks/`, the plugin manifest folders, `.github/`, `.gitea/`, `eng/`, `scripts/build.mjs`, `scripts/validate.mjs` and `.gitattributes` to `@syncfusion-code-studio/marketplace-maintainers`. |
| Plugin digests | `npm run build` writes `digest` (`sha256-<base64>`) for each plugin into `.boldcreate-plugin/marketplace.json`; `npm run build -- --check` in `validate` fails when one is stale. |

The digest hashes, for each file of the plugin folder in path order, `path` NUL `size` NUL `bytes`. Files tracked or untracked but not ignored count. `.claude-plugin` and `.cursor-plugin` marketplaces carry no digest: their formats are not ours and strict validators may reject unknown fields.

## Gitea settings (a repo admin applies these)

1. Confirm Actions is enabled for the repository (Settings → Repository → Actions).
2. Create the team `marketplace-maintainers` in `syncfusion-code-studio` if it does not exist, with read access or higher to this repo. If another name is chosen, update `.gitea/CODEOWNERS`.
3. Settings → Branches → add a protection rule for `development`:
   - **Disable push**, or allow push only to the maintainers team. The `Bold Create Agent` bot accounts are not on the list.
   - **Enable status check**, with the required checks `validate` and `skill-lint` (the job names, as Gitea lists them after a first run).
   - **Required approvals: 2.**
   - **Restrict approvals to allow-listed users or teams:** `marketplace-maintainers` only. The bot accounts are not on it.
   - **Block merge on rejected reviews** and **Block merge on official review requests.** With CODEOWNERS this is what makes a code-owner review mandatory on the protected paths.
   - **Dismiss stale approvals.**
   - **Block merge if pull request is outdated** (recommended).
4. Check it: a test PR touching `third_party/<name>/mcp.json` must be blocked with one approval, with an open code-owner request, or with `validate` red. A PR touching only `README.md` gets a green `skill-lint` within seconds.

Gitea cannot ask for a different number of approvals per path, so the two-approval rule applies to every PR into `development`.

## Releases from signed tags

Consumers read the branch head today. The target is that they read a signed tag and check each plugin's digest:

1. With protection in place and `validate` green on the `development` head, a maintainer creates an annotated, signed tag on that commit: `git tag -s vYYYY.MM.DD -m "Marketplace release YYYY-MM-DD"` (`git tag -s` uses the maintainer's GPG key; `gpg.format=ssh` with an SSH signing key also works).
2. `git tag -v vYYYY.MM.DD` must show a good signature from a key registered on the maintainer's Gitea account (Gitea then shows the tag as verified).
3. Push only that tag: `git push origin vYYYY.MM.DD`. Tags are protected in Gitea (Settings → Tags) so only maintainers can create them.
4. Consumers fetch the tag, verify the signature against the published maintainer keys, and recompute each plugin's digest against `.boldcreate-plugin/marketplace.json` before ingesting it.

Steps 1–3 can start now. Key ownership, tag protection and the consumer-side check (in boldcreate-integrations ingestion) are tracked as a separate follow-up.
