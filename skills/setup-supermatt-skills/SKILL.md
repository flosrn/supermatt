---
name: setup-supermatt-skills
description: "Configure this repo for the engineering skills: set up its issue tracker, triage and tier labels, domain doc layout, external peer policy, and optional QA convention. Run once before first use of the other engineering skills."
disable-model-invocation: true
license: MIT
---

# Setup SuperMatt Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: choose one source for issues and specs. Built-in options are GitHub, GitLab, Linear MCP, and local markdown.
- **Triage and tier labels**: the strings used for the seven canonical triage roles (two category, five state) and three separate tier roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **External peers**: whether `code-review` and `jury` stay on the current host or call a configured Claude, Codex, Cursor Agent, or OMP CLI
- **QA convention** (optional): a place for repository-specific QA authorization, role-play agents, limits, and timing

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- Resolve glossary, map, and ADR paths from an existing `docs/agents/domain.md` first, using its selected layout rather than unused template examples. Preserve configured paths even before the files exist. Where unset, follow domain paths referenced by the repo's existing instructions and discover `GLOSSARY.md`, `GLOSSARY-MAP.md`, their legacy names `CONTEXT.md` and `CONTEXT-MAP.md`, and existing ADR directories such as `docs/adr/` and `src/*/docs/adr/`. Read any map for its per-context paths. Preserve discovered names; use default names only where neither configuration nor existing files supply a path. If candidates conflict, resolve the choice in Section C. Offer a rename only as a second option, and before any approved rename, find and update its references.
- `docs/agents/`: does this skill's prior output already exist, including `cross-model.json` and the optional `qa.md`?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.
- Installed peer commands: `claude`, `codex`, `agent`, and `omp`. Check only whether each command exists. Do not make a paid authentication or quota probe.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Use the host's live multiple-choice capability when available and follow its schema; otherwise ask in chat. Give a one-line explainer only when the choice genuinely branches; skip a question when exploration already settled it.

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Preserve the configured tracker on reruns. For first setup, propose GitHub or GitLab when the remote identifies that forge. A GitHub remote can also host PRs for a Linear project. Offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Linear MCP**: issues live in one Linear project dedicated to this repository. GitHub hosts PRs and CI.
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (such as Jira): ask the user how their tracker does each operation the GitHub template defines (create, read, list, comment, labels, close, blocking, and the wayfinding operations)

For Linear, ask which dedicated project and default creation team to use. Verify them with read-only MCP tools:

1. Identify the workspace with `get_workspace` and resolve the project with `get_project(query)`.
2. Check the project's teams, using `list_projects(query, fields: ["uuid", "name", "teams"])` if needed. Match the project by ID. Resolve the default team's key and ID with `get_team(query)` and confirm membership.
3. Inspect each project team's workflow types with `list_issue_statuses(team)`. When a team has multiple eligible completion or cancellation states, ask which to use. Record the selected status IDs by team.
4. Resolve the GitHub PR repository from its remote or ask if ambiguous.

Use equivalent read operations when the host exposes a different schema. Report inaccessible or ambiguous scope before writing a Linear configuration. Setup makes no Linear mutations.

Record the choice in `docs/agents/issue-tracker.md`. The GitHub, GitLab, and Linear templates carry a "PRs as a request surface" flag. Default it to **off** for new files; preserve an existing value on reruns. Don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

**Section B: Triage and tier label vocabulary.** `to-spec`, `to-tickets`, and `triage` apply triage labels; `orchestrate` reads tier labels and sets missing tiers through session T after READY triage in every harness, or in a ready-issue tier-only session on OMP only. This section always runs. Tier roles describe issue difficulty, not triage state: `/triage` neither sets nor reads them, and its state machine stays unchanged.

On first setup, ask:

> Do you want to keep the default triage and tier labels? (recommended: **yes**)

The defaults are the seven canonical triage roles, each label string equal to its name: `bug`, `enhancement`, `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`, beside three separate tier roles: `tier:light` (small, local, low-risk change), `tier:standard` (normal change, the default), and `tier:heavy` (large, cross-cutting, or risky change). Each tier label string also defaults to its role name. On **yes**, use them as-is. On **no**, collect the overrides so the skills apply existing labels instead of creating duplicates.

On reruns, show the current triage and tier mappings and ask whether to **keep current** (recommended), **reset to defaults**, or **supply replacements**. Keeping current preserves every existing override and fills missing tier rows with their defaults. The selected mappings are authoritative for both the draft and final file; a reset discards prior overrides.

For Linear, inspect workspace and project-team issue labels. Map all seven roles to applicable labels, including the five triage states. Resolve ambiguous names per team and note missing labels for creation during use. Keep workflow statuses separate from these roles.

**Section C: Domain docs.** Preserve the resolved layout and paths from exploration. An existing map or a map selected by the configured layout establishes **multi-context**, even without monorepo signals. Otherwise keep the configured layout, or default to **single-context**. Ask only to resolve conflicting discoveries or to offer multi-context when monorepo signals exist and no layout is established.

For paths still unresolved, single-context defaults to `GLOSSARY.md` at the repo root and `docs/adr/`; multi-context defaults to a root `GLOSSARY-MAP.md` pointing to per-context glossaries. Preserve any resolved legacy or custom names and ADR paths in the layout description, reading instructions, and examples. Domain files are created lazily by the consuming skills; rename an existing file only with explicit user approval.

**Section D: External peer calls.** Ask which mode `code-review` and `jury` should use:

- **`auto`**: select only the hardened Claude or Codex adapter from authoritative host-family metadata. Ask for optional Claude and Codex models and effort values.
- **`host-only`**: start no supported external peer subprocess. Keep the seed profile values and ask no unused profile questions.
- **`claude`**, **`codex`**, **`cursor`**, or **`omp`**: force exactly that adapter. Ask only for that profile's supported values.

Preserve `auto` by default. Recommend `host-only` when the requested executable is missing or the user says its authentication or quota is unavailable. A `default` model answer writes `null`; otherwise record a nonempty string. Claude, Codex, and OMP effort defaults to `"high"` unless the user explicitly chooses the CLI default, which writes `null`. Cursor has no separate public effort flag. A Cursor model value is the complete installed-CLI model specification, such as `claude-opus-4-8[effort=high]`, and stays unchanged.

Before the user chooses Cursor, explain that Ask mode prevents agent edits but inherits local and repository rules, MCP, plugins, executable hooks, and persistent session storage. Before the user chooses OMP, explain that it receives only the prepared evidence bundle and disables repository tools, but cannot fully isolate inherited configuration or MCP and cannot inspect omitted repository evidence.

**Section E: QA convention (optional).** Preserve an existing `docs/agents/qa.md` unchanged. Otherwise offer to create an empty file (default: **no**) for the user to fill with authorized surfaces or commands, budgets, stop rules, forbidden effects, role-play agents, and before-merge or post-deploy timing. An empty file grants no authorization and changes no QA behavior. Do not infer permissions or spend limits from the repository's tools or accounts.

### 3. Confirm and edit

Print the drafts as text in your reply, then ask whether to write them:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md`, and `docs/agents/cross-model.json`
- `docs/agents/qa.md` as an empty file, only if Section E selected creation

A file taken from its template as-is drafts as its name plus the lines you filled in (the repo slug, selected label mappings, resolved domain layout and paths). Done when every file Step 4 will write has its draft printed above the question. Write after the user answers.

For Linear, include the workspace, dedicated project, default team, GitHub repo, status choices, and PR flag in the draft. Verify every scope placeholder is filled and the seven role mappings are distinct.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### External peers

[one-line summary of the selected mode]. See `docs/agents/cross-model.json`.
```

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-linear.md](./issue-tracker-linear.md): Linear MCP issue tracker with GitHub PRs
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping
- [domain.md](./domain.md): domain doc consumer rules + layout
- [cross-model.json](./cross-model.json): external peer mode, model, and effort settings

For every `domain.md` draft, fill the path placeholders with the resolved glossary/map/ADR paths, substitute those paths in the examples too, and remove the unused layout branch.

When a `docs/agents/` file already exists, diff it against its template. Take the template's text, carry over the repo-specific values (the repo slug, resolved glossary/map/ADR paths and layout, and the PR/MR request-surface flag), then apply this run's approved answers. Section B's selected mappings replace any carried-forward label overrides. Show the resulting diff as the Step 3 draft.

On Linear reruns, preserve and revalidate the configured workspace, project, default team, GitHub repository, and per-team status choices.

For `docs/agents/cross-model.json`, require the exact seed shape with every profile present. `mode` accepts only `auto`, `host-only`, `claude`, `codex`, `cursor`, or `omp`. Reject unknown or missing keys. Every `model` is either `null` or a nonempty string. Claude, Codex, and OMP `effort` is either `null` or a nonempty string. Cursor has no `effort` key. Preserve a valid existing file on reruns unless the user changes Section D answers. If the existing file is invalid, draft the seed with the user's answers instead.

Create `docs/agents/qa.md` empty only when approved in Section E, and leave an existing file's contents untouched. This optional convention has no seed permissions or template to merge. When it exists or is being created, add a `### QA` subsection to the chosen `## Agent skills` block pointing to `docs/agents/qa.md` for the repository's QA convention; otherwise omit that subsection.

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's answers, under the same headings as the GitHub template.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` and `docs/agents/cross-model.json` directly later; re-running this skill is only necessary if they want to repeat the guided setup or restart from scratch. If `qa.md` exists, explain that `qa` reads it before writing scenarios and `implement` carries its post-deploy QA obligations into the final message; a newly created empty file leaves the existing QA defaults in force.
