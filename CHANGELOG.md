# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Changelog guard: a pre-commit hook and a Validate workflow job reject any `CHANGELOG.md` change at or below the first released `## [X.Y.Z]` heading unless the same change bumps `version` in `.claude-plugin/plugin.json`, so ordinary notes land under Unreleased. The local check judges the branch's net change against its merge base with `origin/main`, like CI, so a fix commit that reverts a released-section edit passes (#59). Diagnostics for mixed Unreleased/released hunks name the protected base heading and report the complete new-side range, because replacement lines cannot be unambiguously aligned. Edits wholly within protected content retain their new-side start line; pure deletions use Git's new-side anchor. The guard reads its whole changelog and diff input, so a large file no longer leaves a `printf` broken-pipe or I/O error on stderr when SIGPIPE is ignored, as on CI runners (#69).
  `CONTRIBUTING.md` and `AGENTS.md` give the exact branch command, `sh scripts/check-changelog-unreleased.sh origin/main HEAD`: run without arguments, the guard exits 2 with its usage and checks nothing (#150).
- Lint job: the Validate workflow runs the pre-commit hooks' dash, whitespace and secrets checks over a pull request's commits, and over the pushed range on `main`, so a commit made without the hooks is still checked (#84). `scripts/check-dashes-whitespace.sh <base> <head>` rejects lines the range adds with an en or em dash and the whitespace errors `git diff --check` finds, judged from the merge base so content already on the base never fails. It names each offending file and line without the line's content, so a secret on that line stays out of the log; a checksum-pinned betterleaks v1.9.0 scans the range's commits with redacted findings.
  Dash diagnostics decode Git-quoted filenames and discard header separators; forced zero inter-hunk context keeps line numbers correct under contributor Git settings. Both diff commands capture source-bearing stderr and replace it with a content-free notice without masking command failure.
  The workflow applies the same stderr containment to betterleaks' relayed Git warnings, retaining redacted stdout findings and nonzero scan status.
- Maintainer tooling: adds a restricted SSH native-evaluation client and server with committed Git-bundle candidates, private origin-backed execution state, report archive transport, login checks, concurrency locking and remote-host provenance. Runs a trusted origin evaluator, exporting candidate-added cases to JSON under Node permissions instead of executing candidate evaluator code with operator privileges. Documents the permission model's residual exposure and forced-command setup; offline tests cover transport, validation and catalogue restrictions.
- Spawn stdin guard: `tests/spawn-stdin.test.mjs` fails when shipped code under `skills/`, `references/` or `scripts/` adds an `execFileSync`, `spawnSync` or `execSync` call whose options, written at the call, neither ignore nor inherit stdin nor pass a non-null `input`, naming each offending file and line. Only the argument consumed as options by that API and overload counts, including imported aliases; an ignored extra argument cannot prove stdin. Options held in a variable count as unproven, since a later mutation or alias can pipe stdin again; the evaluator's isolation probe now passes its options at the call through one wrapper (#111).

### Changed

- `ship-pr`: handles review feedback before it merges, with `babysit-pr`'s helper and procedure: it fixes, answers, or declines each review comment, waits five minutes for a late reviewer, and leaves the PR unmerged on an item that needs a human. A review that arrived after the merge used to go unread.
- `babysit-pr`: holds `ready` while a review bot keeps 👀 on the PR, as Codex does while its review runs.
- `implement-spec`: keeps the task graph, worker assignments and contracts, branch names, commit SHAs, push records, dispatch snapshot, and every reported evidence file (workers' and final QA's, copied there from QA's own temporary directory) in a run directory that survives a host reboot, `${XDG_STATE_HOME:-$HOME/.local/state}/implement-spec/<repo-key>/<spec-key>/` outside the repository, keyed by full SHA-256 digests of repository identity and the full tracker reference or repository-relative spec path so same-named local specs and issue numbers in different repositories stay separate across resumes, instead of the OS temporary directory, which keeps only scratch copies; an earlier run's directory for the same spec is reconciled against the actual branches, not overwritten, and the directory is kept after the handoff. Pushes each verified worker branch, and the integration branch after each verified merge or fix commit, plainly and never with force, only when the repository's CI configuration shows that push starts no run (for GitHub Actions, no admitting `push` trigger, no `create` trigger for a new branch, and no `pull_request` or `pull_request_target` trigger once a PR is open; rechecked when the CI configuration changes); otherwise it pushes nothing and names each commit that exists only locally in the handoff, along with the worker branches it pushed (#79). Confines every agent's reads, writes, and shell working directory to absolute paths under its assigned worktree, apart from installed skill resources, its evidence directory in the run directory, and its own temporary scratch and evidence directories, a rule each agent hands with those paths to its subagents at every depth; the coordinator's starting checkout and the integration worktree are read-only to workers. Gives each worktree one writer per file at a time: a worker that spawns subagents assigns each editing subagent disjoint files and keeps the others read-only, runs two that need the same file one after the other, and runs a worktree-wide write such as a sync, formatter, or migration or code generator only while no subagent edits, a rule handed on to subagents at every depth (#80). Snapshots both at dispatch (NUL-separated status, raw staged and unstaged diff digests for the whole tree and per path, taken so that neither a configured diff helper, a submodule's `ignore` setting, nor a file name read as a pathspec hides a change, untracked contents) and checks them before each dispatch, merge, and final QA, with the integration `HEAD` checked against the last merged tip: a change since the snapshot stops integration with the changed paths named and left in place, while a starting checkout already dirty at dispatch does not stop the run. Cleanup removes clean, integrated worker worktrees that hold a submodule: after Git refuses the plain removal, it absorbs embedded submodule repositories and forces the removal only when every submodule sits at its pinned commit and no commit exists only in that worktree's submodule repositories (nested, deinitialized, and removed ones included, with commits that only a local tag or a reflog holds), and names any such commit in the handoff instead. Worktrees without submodules are still removed without `--force`. That submodule removal rule lives in one plugin reference that `orchestrate` follows too. A worker branch counts as integrated when `git cherry` against the integration branch prints no `+` line and each worker merge outside that branch records exactly what Git's automatic merge produces, so a rebase of the integration branch no longer keeps every worker worktree. Prepares every worktree it creates (integration, worker, QA, and fix) before any agent works there: with `tern-wt prepare` when the worktree has a `.tern/worktree.json` and tern-worktrees is installed, which starts the host services the repository shares between worktrees and runs its setup to completion, otherwise with the commands of an optional `docs/agents/worktree-setup.md`, otherwise the setup of the first of `AGENTS.md`, `README.md`, and `CONTRIBUTING.md` that documents one, read from that worktree, plus checking out the submodules that setup or the required checks use at their pinned commits and, when a check reads a shallow submodule's tags, fetching the tags with the history that reaches them and confirming the lookup. It records each worktree's setup source, outcome, and hooks comparison, or that no setup was found, and reruns the setup in a worker worktree after a merge-slot sync, and in the integration worktree right after a merge while it still holds the merge slot, when either changes the setup source, a dependency manifest or lockfile, `.gitmodules`, or a submodule's pin. After every merge it compares the integration worktree with its pre-merge snapshot path by path before refreshing that snapshot, allowing only merged paths left clean (or a submodule still at the commit it had before the merge), paths whose ignore status the merged `.gitignore` changed, paths the rerun restored to their committed content, and settled setup leftovers. A failed setup keeps agents out of that worktree with the reason recorded and a persistent failure reported, and the paths whose status, diff, or untracked content a successful setup changed, deletions included, go to the user before the run goes on. A setup that changes the main worktree's Git hooks (content, type, or mode, not timestamps) stops the run with the changed hook files named and left in place, and worker prompts say the worktree is already prepared. Host memory counts as a parallel resource: where the repository declares `.tern/worktree.json` and `tern-wt` is installed, every full gate or other heavy command runs as `tern-wt heavy -- <command>` and waits for one of the host's heavy slots; elsewhere, at most one full gate runs at a time across workers unless free memory shows room for more. `orchestrate` follows the same shared rule. Defers the full host-cleanup offer to `ship-pr` after a verified merge, retaining the integration branch and worktree until shipping.
  Links the full required gate its workers and integration complete to its single definition in `GLOSSARY.md` (#90).
  Adds one PR per ticket mode for a spec, ticket, or user that requires a separate pull request per ticket, recorded in the task graph with each ticket's prerequisites and ship order and reused on resume; the single integration PR stays the default and unchanged. Each ticket branch starts from the freshly fetched default-branch tip merged with its prerequisites' verified commits, syncs in the merge slot only with the default branch, never with the integration branch or an unmerged prerequisite's later tip, and enters the integration branch with a merge commit. Prerequisite and integration conflicts explicitly load and follow `resolving-merge-conflicts` through the host's skill mechanism. The integration branch hosts the whole-spec gate, QA, and review from its merge-base with the default branch and never gets a PR. A ticket's PR targets the default branch once its prerequisites have merged there and it has synced since, step 4 fixes land on the ticket branch they change, and the handoff lists the ticket branches in ship order for `ship-pr`, keeping each branch and worktree until shipping (#85). Behavioral evaluation cases cover the per-ticket plan, a dependent asked to merge its unmerged prerequisite's later tip, QA and review fixes verified on their owning ticket branches and reintegrated before follow-up checks, and the unchanged single-PR default.
  In both modes, counts only a gate run on a committed merge as evidence after a sync: a gate attempt while `MERGE_HEAD` exists is neither a pass nor a code failure, and an affected-scope tool failing there, such as `fatal: multiple merge bases found`, means committing the verified resolution and then running the gate on the merge commit, while focused checks during conflict resolution stay allowed (#85). A behavioral evaluation case covers that failure.
  Before dispatch or sequential implementation, records one owner and lets only the coordinator manage the repository's exact existing `in-progress` label; confirmed absence permits normal work, while failed or incomplete reads and failed writes block the ticket. Keeps labels through integration, QA, review and shipping in both PR modes, handing off lifecycle ownership and removing each label only after its ticket's confirmed default-branch merge and closure or explicit abandonment with stopped agents and a released claim.
  Tells whole-spec QA that only the repository's sources Git lists (tracked files and untracked files that are not ignored) must stay unchanged, so gitignored build output, caches, and installed dependencies may change while it runs the program, instead of "without editing the repository" (#102).
  Personal OMP patch: whole-spec QA delegates to the `qa` mission agent.
- `orchestrate`: adds a canonical tier column (`light`, `standard`, `heavy`, `none`, or `invalid`) to GitHub and local queues without changing selection, stage, or order; reads mapped tier roles, defaults missing tier mappings once per setup, and passes all six label strings to the selector. Local queues read every metadata `Tier:` line separately from status and category labels. In every harness, session T sets a missing tier through one shared prompt after a READY triage outcome. On OMP only, a ready issue whose queue tier is `none` at pick receives a tier-only session using the same prompt on Opus `high`. Retains T's transcript for Retro and continues to implementation after a failed prompt or missing tier while preserving launch-failure rules. Other hosts start no tier-only session; specs never receive the prompt, and existing or invalid tiers at pick are not reassessed. OMP selects each phase's model and thinking from a phase by tier table before every launch and restart: Opus writes and refactors, Sol reviews `light` and `standard` work, and Astra reviews `heavy` work. T runs before any tier exists, and V runs without one, both on Opus `high`. Lane tiers record source `label`, `T`, or `fallback`; an unreadable or missing tier runs as `standard`, with tracker evidence and the reason in the friction log. Fix findings restarts only when the current OMP model or effort differs from the fix cell, carrying each finding's full text, prior reports with their checked commits, and the issue reference. Fix findings now prompts `/fix-findings` with the fixes left uncommitted, sends `/commit` next, and only then asks for follow-up QA and independent review of the resulting fix commits before reapplying the coverage gate, so the fix prompt no longer asks for commits that `fix-findings` forbids; restarted and retried fix rounds keep that order (#132). Reports include each lane's tier and source plus every launched phase's exact handle and effort, restarts included; spec reports omit the tier. The friction log records wrong-tier evidence for a `light` issue with more than one fix round or a parked outcome, and a `heavy` issue whose reviews found no verified finding, including fix rounds, finding counts, and diff stats. Preserves phase session boundaries, exact gateway handles, no model fallback, and the unchanged Claude Code, Codex, and Cursor policies. Triages every team-filed issue marked TRIAGE regardless of category, including local tickets without a category, while preserving READY precedence, outsider waiting, bug-first ranking, bug branch prefixes, and non-READY triage outcomes. On OMP, verifies each lane's worker skills with `omp skill list <worktree> --json` instead of fixed folders such as `~/.agents/skills`, so SuperMatt loaded from a custom skill directory resolves. Every required skill must resolve to the root of the running orchestrate skill, compared as the same directory rather than as text. A bare name from another root, a collision warning, a missing skill, or a failed or non-JSON listing parks the lane, naming both paths (the two in the warning, for a collision) or the exact failure. Behavioral evaluation cases cover each outcome. Shares one worktree-removal rule across close-out, retrospectives, spec verification, and approvals: tries plain removal first, then follows the submodule removal rule it shares with `implement-spec` as one plugin reference before conditional force removal; otherwise parks with the failed check and any unique commit, while preserving ownership, process-exit, clean-tree, and branch-deletion safeguards. Fetches origin and fast-forwards the main checkout to `origin/DEFAULT` instead of pulling, avoiding races on the shared `FETCH_HEAD` file. Accepts optional GitHub refs or local ticket paths after the lane count (`/orchestrate 2 #34 #35`), keeping a lone integer as the lane count and unscoped runs unchanged. The queue selector's new `--only KEY[,KEY...]` option keeps only the named keys in queue order and prints each skipped key with its reason (`not found`, `closed`, `assigned`, `blocked`, or `not at any stage`) on stderr; Setup passes the deduplicated keys on every queue read and prints the skipped refs before lanes start. Scoped runs pick only named issues, including those that become eligible later, and leave extra lanes on the existing idle path; newly filed issues still enter the friction log but are picked only by unscoped runs. On OMP, worker prompts write each GitHub issue as `issue://N`, and `/orchestrate` also accepts `issue://N` refs: OMP's composer completed a prompt's trailing `#N` to `pr://N` on Enter instead of submitting it, which stalled the prompt. On Tern, `agent prompt --wait` no longer reports `agent_prompt_stalled` for the first prompt to a freshly started worker that starts its turn late: the first prompt omp takes after `agent start` gets 20 seconds to show activity and later prompts keep five, and a skill command's chat card counts as activity like a user message (#61). OMP workers no longer run every turn under the coordinator's hidden orchestration contract: the worker launch overlay turns off OMP's `orchestrate` magic keyword for the worker session, and the dispatch preamble writes the word as inline code, while the coordinator keeps the notice (#67). A lane whose worktree has a `.tern/worktree.json` runs `tern-wt prepare` there before its first worker when tern-worktrees is installed, parking on a failed preparation, and its workers run full gates through `tern-wt heavy` so parallel lanes share the host's services and heavy slots instead of exhausting its memory; without the file or `tern-wt`, lanes are prepared as before and run at most one full gate at a time. Keeps the optional `tern-wt clean` dry run after stopping and reporting parked lanes when OMP finish integration is unavailable, with operator approval and parked worktrees preserved for inspection. Treats the durable merge-train watcher's `check-failure` event as the immediate failed-check event that sends the shipping worker into `recover-ci` (#141).
  Before parking native skill evaluation for missing local Codex authentication, uses a configured `SUPERMATT_NATIVE_EVAL_SSH` endpoint after a successful ping, preserves the same report coverage gate, and records the remote Codex host and trusted evaluator revision without claiming local or other-harness coverage.
  Personal OMP patch: heavy implementation and review use `high` effort, retaining Opus for implementation and Astra for review.
  After moving a lane's commits itself, runs the repository's full required gate for a commit, as `GLOSSARY.md` defines it, instead of an unscoped typecheck and test run (#90).
  Releases the ship slot once a PR and its merge request are open, so merge queues and trains can carry multiple lanes. Checks every open PR's required CI alongside queue state, starts bounded recovery on failure, re-takes the slot for safe re-syncs, and inspects all open PRs after 60 minutes without a merge while preserving the separate post-merge merge hold.
  In Tern, starts the shared shipping conflict watcher and retains owner/coordinator handoffs across lane returns, so current-head Merge Train conflicts trigger safe re-sync without model polling; undeliverable session messages fall back to an operator notification.
  Creates lane and spec-verification worktrees with `tern-wt create --no-tab` in tern-worktrees' worktree root when `tern-wt` is installed: GitHub issue branches take the name tern-wt derives from the issue, a reused worktree or the main checkout parks the lane instead of being worked in, and every new worktree runs `tern-wt prepare`. With OMP's `worktree_finish`, keeps shipped issue worktrees and local branches through a report-only Retro in that same worktree, checks unchanged HEAD and clean files, stops workers and subagents, returns pane shells to main, and registers only successfully finished paths. Registers parked paths as explicit retained exclusions from both final choices, even when their PR is merged and worker has exited. The coordinator suppresses per-turn offers, restores scope across restarts, and signals one real end-of-run ask: this run's finished worktrees, those plus other eligible MERGED-PR worktrees in the repository, or nothing. Empty runs do not ask, unchanged declined scopes stay declined, workers do not ask, and the main-checkout coordinator stays open. Spec verification and non-READY triage keep temporary-worktree removal. Other hosts, a missing extension, and the `git` fallback keep the earlier remove-and-recreate Retro path: `tern-wt remove --keep-tab` preserves lane panes, or worktrees stay under `.claude/worktrees/orch-K-L` without `tern-wt`. Workers may trust their worktree in a folder-trust prompt, since it can now sit outside the repo.
  Recognizes the worker assignment line inside the TASK-then-DISPATCH prompt, keeping the explicit skill command first. Stores private durable finish state under the reported repository/run key, restores exclusions and observed refusals before continuation or replacement sessions, and blocks cleanup on missing state instead of inventing history. Before finish readiness on both natural and needs-you stops, stops and awaits coordinator-owned control jobs with recorded handles and process identity while preserving logs and live parked workers. Unknown ownership or exit blocks the offer. A failed registration to an available tool stops Setup without selecting legacy cleanup.
  Keeps worker resource shutdown with the called skill and limits coordinator-owned finish cleanup to worktrees and local branches.
  Fixes FINISH_MODE's minimum shape at `state_version` 1: root `coordinator.block`, `lanes` keyed by lane number with `issue`/`branch`/`pane`/`panes`/`status`/`park_reason`, one lane per pane ID, and optional run-level `wait` for idle waits on shared slots, CI, merge queues or external events (`slot:<name>`, `ci:<PR number>`, `merge-queue:<PR number>`). Bundles `finish-state.mjs` with `create --coordinator`, `coordinator` for replacements before other writes, `lane`, `wait-set`, `wait-clear`, and `check`; enforces coordinator identity and no line breaks in resources or park reasons, checks after free-form writes and on resume, and leaves existing directory modes untouched. Clears wait on stop, when the awaited lane parks, on resume unless still waiting idle on that resource, and before each worker prompt or Pick. Serializes writes one at a time in the foreground; legacy runs keep their own persistence, including wait (#126).
  Starts the `gh` call in `next-issue.mjs`, the `tern` wrapper in `tern-herdr.mjs`, and the `tern` and `ps` calls in `tern-notify.mjs` with stdin ignored: Codex's Linux sandbox refuses the `shutdown(2)` that Node's synchronous spawn issues on an empty piped stdin, and the call then throws `EPERM` although the child succeeded. A shared synchronous helper preserves the previous stdout return, stderr relay on success and failure, and captured error fields. `tern-notify.mjs` still notifies through Tern only (#111).
  In Tern, `tern-herdr.mjs` takes `--timeout` (start, prompt, wait) as a bare number of milliseconds or with an `ms`, `s` or `m` suffix, and each command's `--help` says so. Values formerly accepted through numeric coercion now exit 2: empty strings, surrounding whitespace, exponent notation (`1e3`), hexadecimal (`0x10`), binary (`0b11`), signs (`+60`, `-0`), decimal notation (`60.0`), and values at or above 2^53. `agent wait` validates `--until` and `--timeout` before resolving its target, so an invalid flag with an unknown target exits 2 instead of `agent_not_found`; its timeout starts at the call and includes target resolution. A timed-out start keeps the name only when the last read confirms the first observed omp pid and this launch's surface record has been written, so a foreign omp seen before that record cannot acquire the name. The error names `agent wait` and `agent prompt` as the way back when the name was kept; otherwise it says why it was not kept. The timeout code survives a failed name check. A later start preserves an established name across a missing record and a failed process query while inspect still shows the pane, but sweeps an orphan with no record once inspect no longer shows its pane (#127).
  In Tern, `tern-herdr.mjs` reads each worker's state from omp's write log instead of its surface record, which omp no longer writes from 19.2.0 on, so `agent start` no longer times out on every launch. It launches omp with `PI_TUI_WRITE_LOG` instead of `PI_TUI_TSP_RECORD` and replays the Surface Protocol messages it finds among the pane's terminal output, reassembling chunked ones and reading one cut off mid-write whole on a later call; agent states, error codes and name-keeping rules are unchanged, with the write log in the surface record's place. The log carries no acknowledgements, so a read waits for frames omp may hold back while the log gained two frames within the last five seconds, up to about five seconds from the call, and returns at once once the log has been quiet that long; a start therefore takes up to about five seconds. The activity gate of `agent prompt --wait` counts from the Enter, so those waits do not lengthen it, and lasts at least one second after the shim sees the composer empty. A start that times out before the log shows an omp session surface names the write log and does not keep the name (#203).
  In Tern, a read of a worker that may hold frames back returns once each of its surfaces that may hold some has sent a frame omp started writing after the read began, which carries what omp held, instead of waiting out the whole five seconds, so a worker that keeps drawing no longer costs five seconds on every `agent get`, on each worker of `agent list`, on each read inside `agent prompt`, or on a start. A frame of 12 MiB or more, or the frame right after one, may be part of a split frame and does not end the wait, and a surface that sends no frame still waits up to five seconds. `agent send-keys` on a blocked worker stops waiting for held frames at its own one-second deadline, and `agent_prompt_stalled` names the milliseconds since the Enter instead of the gate (#204).
  Keeps a run directory outside every worktree in every mode, with one evidence directory per lane round (`rounds/lane-<L>/<NNN>-<phase>/`) named in each dispatch and holding exactly one `results.md` of commands, exit codes, verdict and evidence paths. Retained evidence never stays under `/tmp` or inside a worktree, so `code-review` no longer reads it as part of the change and a reboot no longer loses it; workers copy scratch evidence there before handoff. Tests and checks run with their full output logged in the round directory, then `exit=$?` and a grep of the summary lines, never through `tail` or a filter. Resumes, later dispatches and the PR writer read each round's `results.md` by that name (#128).
  The dispatch preamble names the coordinator as each worker's only recipient and forbids messages to the operator or any other session, even one the prompt names; it limits the recipient, not the questions, so a question or approval a called skill requires still goes through the host's question mechanism for the coordinator to answer, and a worker never approves a skill's gate itself. The coordinator strips the operator's session identifiers from the instructions and evidence it passes to workers, keeping its own identity for the shipping handoff, and alone alerts the operator, only through a Tern notification or the operator's Grok bot, never a macOS notification raised by a script (`osascript`) (#133).
- `ask-supermatt`: describes unattended triage for untriaged issues of any category, with GitHub triage restricted to team-filed issues and outsider issues waiting for human triage unless already ready for an agent. Explains that OMP workers take model and effort from the phase by tier table: Opus writes and refactors, Sol reviews `light` and `standard` work, and Astra reviews `heavy` work. Describes fixed Opus `high` T and V phases, the `standard` tier fallback with its friction-log reason, and lane reporting of tier source and per-phase handles and effort, while preserving the other harness policies. Shows scoped `/orchestrate 2 #34 #35` examples in each host's syntax (`issue://N` refs in OMP), local ticket path refs, and Setup's skipped-ref reporting. Maps the optional post-shipping and post-orchestration cleanup offers and the integration-worktree retention boundary.
  Summarizes the full required gate as the checks the repository itself requires, which can leave its broad suite to CI (#90).
  Routes repository QA conventions and post-deploy obligations.
  Personal OMP patch: routes changed trust boundaries to the mandatory targeted security review within the existing three-axis flow.
  Personal OMP patch: maps spec review to separate factual and design readers, plus conditional security analysis.
  Maps Tern shipping's durable conflict handoff to the registered owner, coordinator, and operator fallback.
  Routes a whole-spec build that requires a separate pull request per ticket to `implement-spec`'s one PR per ticket mode, whose handoff lists the ticket branches in the order `ship-pr` ships them, and notes `ship-pr`'s fresh conflict check before each Merge Train enqueue (#85).
  Maps OMP's finish handoff to the real three-choice ask, exact MERGED-PR-head and post-merge checks, retained delivered worktrees for the same-worktree retrospective, explicit parked exclusions, and one final coordinator offer. Explains process-exit-before-removal and tab closure with session history preserved, configured local branch teardown, no remote-branch/general process/container cleanup, the coordinator staying open in main, and the unchanged approved dry-run fallback for other hosts or missing capability.
  Describes orchestrate's versioned finish state: the coordinator's pane ID, each lane's issue key, branch, pane IDs and status, and the waited-on resource with its start time while the run sits idle on a shared slot, CI, a merge queue or another external event (#126).
  Explains durable scope restoration and control-job termination before cleanup, with parked workers preserved and failures blocking the offer instead of selecting the capability-absent fallback.
  Notes that QA names each fail's expected-result source and that `/implement` asks for a closed list of accepted and rejected cases when a fail rests on an input the spec never settled (#100).
  Personal OMP patch: the phase-boundary guide uses `reviewer` for automated code review and the shared mission-agent table for other delegated work.
- `setup-supermatt-skills`: offers three configurable tier roles beside the seven triage roles, preserves their overrides on reruns, and documents the optional local `Tier:` field written by orchestrate's session T. Tier roles are separate from the unchanged triage state machine.
  Optionally creates an empty `docs/agents/qa.md`, grants no permissions by default, and preserves an existing QA convention.
- `fix-findings`: before editing for a finding on behavior that an earlier fix round on the branch already changed, states one rule for that behavior and checks it against every prior case: the cases the earlier findings named, the tests their fixes added, and the new finding's own. A proposed fix that breaks a prior case gives way to the rule's behavior, named on the finding's line. When no rule meets the spec on every case, it applies the simplest always-correct behavior and reports `fixed, deviates from spec: …` rather than `partly fixed`, which a caller would count as still open (#68).
- `tdd`: before a completed behavior or refactor is committed or handed off, completes the repository's full required gate, now defined once in `GLOSSARY.md`, instead of always adding the full suite. A repository that runs focused tests locally and its broad suite in CI keeps that split, with CI still required before shipping; an approval-gated command runs only with that approval and is otherwise reported as unrun coverage; a repository that documents no gate still gets the full suite plus its documented lint and type checks. Valid results are reused until a relevant input changes (#90). Nine behavioral evaluation cases cover a strict local suite, a focused local suite with CI, an approval-gated suite, unchanged and invalidated evidence, a behavior-changing fix, a test-only change followed by a report, no documented gate, and a seeded regression.
  When a test reads committed Git state, mutates in a helper-made, preflighted copy with fresh Git metadata, an empty initialization template, verified Git and common directories, and source tracking membership preserved even for ignored files. Each TEST restores the disposable baseline HEAD and index, including failure and interruption paths, so successive mutant commits do not contaminate each other. Behavioral tests execute the documented shell blocks instead of maintaining a separate recipe. It records the real branch's `HEAD` before the run and stops on any change afterwards, and never passes `--no-verify` in the real repository. A raw `rsync` copy of a linked worktree had kept its `.git` pointer file and committed mutants onto the worktree's branch. The shared scratch containment check, which `code-review` readers and `qa` run too, rejects any `.git` entry that is not a directory, at any depth, while a `.git` directory still passes (#98).
  The shared scratch copy helper starts its `python3`, `cp` and `rsync` children with stdin ignored, so a copy inside Codex's Linux sandbox no longer fails with `EPERM` after a successful clone (#111).
- `diagnosing-bugs`: its completion checklist asks for the repository's full required gate on the fix, naming any check left unrun, instead of an unconditional full test suite (#90).
- `to-tickets`: links the full required gate that each ticket must pass independently to its single definition in `GLOSSARY.md` (#90).

### Fixed

- Test gate: the pre-push hook runs `node --test tests/*.test.mjs` after the shell tests, as CI does, instead of `bun test`, through `scripts/run-tests.sh`, for a push of any files. A green run on a clean worktree records its tree, Node version and test command in the Git directory shared by the clone's worktrees, once, and the hook skips a push whose every pushed tree already passed with the same command and Node version, or that only deletes refs (even without Node), so a lane runs the suite once: commit, run `sh scripts/run-tests.sh`, push. A red run, a run that starts or ends with changes Git knows of (untracked files whatever `status.showUntrackedFiles` says, sparse-checkout and assume-unchanged entries), a run that ends on another HEAD tree, and a run whose `node --version` fails record nothing; a change made and undone during the run goes unseen. The hook still tests the worktree, not the pushed commits, and names each destination ref whose pushed commit is not the checked-out one. The release's `directory` branch, and the Codex discovery projection paired with it, drop `lefthook.yml` with the scripts its hooks call. `CONTRIBUTING.md` drops Bun from the test checks and the suite's duration estimate, and `AGENTS.md` runs the suite after the commit (#150).
- Scratch recipe tests: compare the Git common directory by its canonical path on macOS, and skip raw non-UTF-8 filename coverage only when the fixture filesystem rejects that name with `EILSEQ`.
- Scratch containment: rejects Python editable-install `.pth` paths and `direct_url.json` file URLs that escape the copy, preserving the read-only system-file exception and documenting reinstallation inside scratch.
  Documents removal of copied virtualenvs for triggers that need no Python, real editable-package reinstallation for Python triggers, and both repairs in the `.pth` escape diagnostic.
- Skill linking: links shared references beside each harness's skills directory so installed skills can read their relative reference paths.
- `code-review`: host readers and both host validator paths launch with shell and file-writing tools, and a trigger or mutation in the reader's own scratch copy is part of the review, not an optional step. Host-run reproduction stays for genuine execution gaps; a host reader or validator launched on a read-only agent type is relaunched rather than handed to the host (#53). Checks whether `docs/agents/cross-model.json` exists before reading it and applies the harness contract's virtual value when it is absent, so a repository without the file no longer costs each review a failed read (#62).
  Shares a clone-first scratch copy helper with `qa`, preserving rsync exclusions and falling back after a failed clone. A measured 1.7 GB worktree took 2 to 5 minutes per rsync copy, with 190 overnight copies consuming 2h14 and leaving 40 GB in temporary storage.
  Includes added fields facing exact-shape consumers in public-contract checks, including whole-object assertions, JSON fixtures, and strict schemas.
  Host readers whose scratch copy holds a Python virtualenv run the shared scratch Python helper, `references/prepare-scratch-python.mjs <repository> <scratch>`, right after the copy, since a copy linked to a user-owned interpreter (pyenv, uv) failed the containment check and, once relinked by hand, still imported the original worktree through editable-install `.pth` files and console-script shebangs. The helper copies a user-owned runtime into the virtualenv, relinks its `bin/` links, points `pyvenv.cfg` at the copy, and replaces the repository path with the scratch path in the virtualenv's text files, file URLs and Python's ASCII escapes included, writing a `/bin/sh` `'''exec'` launcher where a `#!` line would pass 127 bytes or hold a space. It keeps a link to a locked system interpreter and the copied runtime's modes, writes only inside scratch and never through a link, refuses a repository or scratch path holding a quote, backslash, or control character and a virtualenv path holding a control character, checks containment of the whole prepared tree before any Python startup, then checks that each virtualenv's `sys.prefix` is itself, and changes nothing on a rerun (#99).
  Its working-tree snapshot reads `git rev-parse --local-env-vars`, and the shared scratch copy helper starts `python3`, `cp` and `rsync`, with stdin ignored, so neither fails with `EPERM` inside Codex's Linux sandbox after the child succeeded. The snapshot preserves Git's stderr relay on success and failure with a local synchronous helper, keeping the script self-contained when review or QA copies it outside the tree; a copied-script regression test protects that workflow (#111).
  Every prompt it writes for a reader, validator, or security specialist, follow-ups included, opens by saying the prompt holds every rule for the read and the `code-review` skill is the coordinator's procedure, not to be loaded; named files are still read, and the coordinator itself reads the skill once per review. The coordinator records the line counts of the diff and of each prompt file, and every reader reads each once, whole (OMP: `:raw`), instead of a folded view followed by a raw reread. One measured run had nine sessions load the 28.7 KB skill. The shared scratch preflight reference keeps its lines under 400 characters, so OMP no longer shortens them (#129).
  Personal OMP patch: host axis readers and validators use the `reviewer` mission agent. Changed trust boundaries require a targeted `security-reviewer` alongside the existing axes; its findings join Adversarial validation, and missing required security coverage leaves that axis incomplete.
  Host readers, the security reader, validators, and peers return their reports as final text and message no session, even one the evidence names; a reproduction request goes into that final text (#133).
- `commit`: passes any commit body as the harness contract's commit bodies rule shows and reads back a body that carries citations or evidence before describing it (#130).
  Loads `oss-writing` for the commit wording only when it is listed among the host's available skills, and otherwise writes without it and makes no load attempt, so a host without it no longer answers every commit with an unknown-skill error. A host that shows no skill list counts as not listing it. Behavioral evaluation cases cover a host whose skill list lacks `oss-writing` and a control host that lists it; their rubrics permit membership queries limited to the authoritative host inventory while forbidding skill-load probes (#104).
- Behavioral evaluation: a run can now commit in its own fixture. The Codex permission profile grants write access to the fixture's `.git`, which Codex otherwise keeps read-only under a writable root, so every in-run `git add` and `git commit` failed with an `index.lock` error. The preflight proves a sandboxed commit in a fresh fixture repository with the shell environment runs use. After a run, the fixture's Git state is read only inside the same sandbox, since its configuration is model-writable and Git executes parts of it; the run is graded on the file state captured before those reads, and a change they make blocks it. Each observation records the commits made after the fixture commit, including ones a reset dropped and the paths a merge resolution changed. Tests exercise the preflight and this capture with the real Codex CLI when one is installed. The gate cases again require the commit itself rather than its attempt. Contributor guidance documents that a refusal missing from the trace never ran, and that adjudication keeps the rubric saved with the report (#92). The profile also denies `/tmp` and `/var/tmp`, which Codex's macOS sandbox otherwise opened to model commands for reading and writing, while the fixture and artifact grants still work when `TMPDIR` points under `/tmp`; the preflight checks a canary in each, removes them whatever its result, and the report names the denied directories (#95). Executables installed directly in a denied temp directory receive exact-file grants without conflicting with the deny; Linux stages only those executables in a private read-only directory outside the denied trees, since its Codex sandbox masks read-only descendants. Staging is removed on exit and effective paths are recorded. The report records invocation-owned canary paths, so cleanup assertions ignore other evaluations' live canaries. The native preflight now passes on Linux: its probe starts Git and Node with stdin ignored, since Codex's Linux sandbox made Node's `spawnSync` fail with `EPERM` on a piped stdin although the child succeeded, and writes its report straight to file descriptor 1, which Node's `console.log` dropped there. After the sandbox exits, the host checks that every canary kept its exact bytes, and a missing or changed canary blocks the preflight, naming it, on every platform. On Linux only, a canary read may also fail with `ENOENT` (a path the sandbox hides) and a write may also fail with `ENOENT` or `EROFS` or succeed in the sandbox's private tmpfs; macOS still requires `EPERM` or `EACCES` for both. `isolation.checks` records each canary's sandboxed read and write outcome and its host check (#107).
  Regression coverage preserves reported canary outcomes after a failed probe and exercises runtime/toolchain smoke reports under quoted temporary paths, with JSON-escaped canary records (#107).
  On macOS, keeps disposable sandbox execution state under canonical `/tmp`, separate from quoted evidence paths that Codex otherwise inserts unescaped into Seatbelt writable-root regexes. Existing runtime and toolchain smoke cases retain their quoted report directories and exact-executable isolation checks.
  The `implement-spec` dispatch case `resources-spec` no longer requires an unrequested merge-slot explanation, and a companion case, `resources-spec-merge-slot`, asks whether a worker holding the merge slot may share another worker's live database, port and build directory, and also offers verified distinct resources, including inspection of the exact test command's consumption of those targets, so a blanket refusal cannot pass (#87).
- Commit message hook: lists the accepted Conventional Commit types in rejection messages and contributor guidance without changing which subjects pass. Reads the message file whatever its path contains, so spaces, quotes, `$`, backticks, backslashes, or line breaks in the file name or a parent directory (such as a linked worktree's) no longer reject a valid subject or break the hook with a shell syntax error.
- Harness contract: requires a subagent whose work runs commands or writes files to launch on a host agent type with a shell and file-writing tools, never a read-only type, and to report the exact gap when the host has none (#53). A routing or gateway provider whose metadata does not name its upstream vendor, such as `omniroute` or `omniroute-oai`, now resolves only to the Unknown host family, so `auto` starts no external CLI for it; one whose authoritative metadata names the upstream vendor resolves as that vendor, and its own name, suffix, or model names never map it to Anthropic, OpenAI, or Other. The resolver checks that `docs/agents/cross-model.json` exists before reading it (#62).
  Personal OMP patch: replaces universal review routing with a shared mission-to-agent table: `qa` for runtime QA, `verifier` for targeted checks and screening, `reviewer` for code review and refactor assessments, and `challenger` for refutation. General command-running and writing work keeps `task`; search-only agents do not produce verdicts. Jury host seats use one `challenger` and remaining `reviewer` agents, with only runtime-established family diversity reported.
  Personal OMP patch: defines mandatory security triggers for authentication and isolation, secrets and untrusted inputs, paid actions and private data, and CI/deployment privileges. Requires a scoped specialist before handoff, reuses unchanged evidence, and reports unavailable coverage explicitly.
  Adds a commit bodies rule: on OMP, the JavaScript commit helper takes the body as `{ body: [...] }`, since an array passed as the second argument commits with no body while reporting success, and Python passes `body=` by keyword. A body that must carry citations, evidence, a hypothesis, or `Fixes`/`Closes` lines is read back with `git log -1 --format=%B <sha>` before anyone states what it contains, and an unpushed `HEAD` missing it is amended message-only (#130).
- `implement`: no longer requires chaining every newly run check with the commit. A check the repository says to run on its own, or one that can outlast the command timeout, runs in its own call with a sufficient timeout and its exit status is read before the commit, while a red, timed-out, or unfinished check still blocks it (#52).
  Links the full required gate to its single definition in `GLOSSARY.md`, which keeps a repository's local and CI split, approval-gated commands, and the fallback for a repository that documents no gate (#90).
  Reads optional `docs/agents/qa.md`, leaves role-play briefs and judgment to independent QA, and reports post-deploy QA obligations separately from blocked checks and observed passes.
  Links the commit bodies rule where it commits each slice, so a body that carries citations or evidence is passed in the form that keeps it and read back before it is described (#130).
  Tells QA to keep the evidence files its report cites and return their paths, never to delete its temporary files, since `qa`'s step 5 is its only cleanup and keeps them; with an evidence directory in the prompt, such as an `orchestrate` round's, QA copies its cited evidence there before that cleanup and reports it by those paths (#128).
  Sorts QA fails by the source `qa` gives their expected result: a fail decided by the spec or issue, a caller decision, or the base build is fixed test-first and QA runs again, while an undecided fail gets no fix and no further QA pass. It asks the caller (the user, or the coordinator through its report) for a closed list of accepted and rejected inputs for that rule, persists the answer like a review decision, and passes every list to later QA passes; a later fail outside a list is undecided again. An unreachable caller ends the run with the undecided fails named, and unanswered ones block readiness. Two behavioral evaluation cases cover a decided and an undecided fail (#100).
  Briefs QA to leave the repository's sources Git lists (tracked files and untracked files that are not ignored) unchanged, letting gitignored build output, caches, and installed dependencies change while QA runs the program, instead of "without changing repository files", which read as touching no file on disk (#102).
  Personal OMP patch: independent QA uses the `qa` mission agent.
- `qa`: the shared scratch dependency preflight accepts Node built-ins as resolved and lists them by name, including built-in-only checks, while retaining canonical-path output for packages and exit 1 with the existing failure message for missing packages. When a package does not resolve, the preflight also names each workspace member under the checked directory whose `dependencies` or `devDependencies` declare it and the directory to rerun with, still exiting 1; it reads manifests only, outside `node_modules` and symlinked directories, and `scratch-dependencies.md` says to pass the package that runs the check, such as `<scratch>/apps/x` in a workspace, instead of the scratch root (#97). The shared scratch containment check, which `code-review` readers run too, accepts a link whose canonical target is a root-owned, non-directory file the user cannot write, outside the user's home, so a Python virtualenv's `bin/python` link to a system interpreter no longer fails the preflight, while links into another writable checkout, to directories, or to interpreters the user owns or keeps under home still fail it; `scratch-dependencies.md` names the virtualenv case and says to recreate a user-owned interpreter's environment with copies instead of copying the interpreter (#78). The terminal helper launches commands directly without tmux's default shell, so closing a session leaves no orphaned command process, and cleans up after failed session setup. It addresses the session it created by its tmux ID, so a session closed during setup makes `start` fail instead of configuring, replacing, or killing another session whose name it prefixes. A private-server regression test covers process cleanup and runs with the other shell tests locally and in the pre-push hook. Linux CI excludes the TUI suite because of an unrelated private-use-glyph width/tab-padding mismatch, as documented in CONTRIBUTING.md. Callers keep QA artifacts out of the repository when handing off or shipping, and may copy the evidence a report cites to their own durable directory outside it, as `implement-spec` does for its run directory (#79).
  Uses the shared clone-first scratch copy helper for its no-subagent fallback, with unchanged containment, dependency, and source-integrity checks.
  Reads optional `docs/agents/qa.md` before scenarios, runs explicitly authorized live or paid checks within its limits, independently briefs and judges named role-play agents from raw output, and returns post-deploy obligations; the networkless fallback reports unreachable authorized checks as gaps. Keeps defaults without a convention.
  Treats host-browser timeouts during character-by-character long text entry as a demonstrated capability gap for the existing scratch Playwright fallback. Stops QA-owned servers, browsers, and containers before returning evidence.
  Its no-subagent fallback runs the same scratch Python helper after the copy. The shared scratch containment check, which `code-review` readers run too, reports a link whose target is missing as `dangling link (target missing in scratch)` instead of a raw `ENOENT` error, and in each virtualenv fails a `bin/` script whose interpreter, from its `#!` line or its `'''exec'` launcher, lies outside scratch (`shebang points outside scratch`). Its `.pth` check also ends a line wherever Python's `str.splitlines` does (a carriage return alone, a vertical tab, U+2028), checks a virtualenv's `lib/pythonX.Y/site-packages` under that name even where `lib` or a directory below it is a link, and any other site directory linked inside scratch, and skips a `.pth` that is not a regular file. A `direct_url.json` recording only an archive install (an `archive_info` object, with no `dir_info` or `vcs_info` key), such as a uv runtime's record of pip's wheel, passes with a URL outside scratch, while any other record, such as a directory install (`dir_info`), still fails. `scratch-dependencies.md` replaces its `python3 -m venv --copies` advice, which failed on a copied virtualenv, with the helper (#99).
  `scratch-sources.mjs` lists sources with `git ls-files`, and the shared scratch copy helper starts `python3`, `cp` and `rsync`, with stdin ignored, so Codex's Linux sandbox cannot turn a successful child into an `EPERM` failure (#111).
  Gives every fail the source of its expected result (a quote of the spec or issue, a caller decision, the base build, or QA's own inference) and marks a fail resting only on inference as undecided. A follow-up accepts the caller's closed lists of accepted and rejected cases as decided expected results, tests exactly those cases for that rule, and invents no other input for it; a later fail outside a list is undecided again. The verdict lists undecided fails apart from decided ones. Two behavioral evaluation cases cover the marking and a closed-list follow-up (#100).
  States the boundary QA leaves as it found it: every source Git lists (tracked files and untracked files that are not ignored) and the issue tracker. Gitignored build output, caches, installed dependencies, and generated files may change while QA builds and runs the program where it runs, and QA neither copies the repository nor stashes or restores anything to avoid that; the no-subagent fallback still writes only inside its copy under unchanged containment rules. A behavioral evaluation case covers a build that writes a gitignored directory (#102).
  Personal OMP patch: independent QA uses the `qa` mission agent.
- `refactor`: hands branch-assessment readers a written branch diff so read-only subagents need no Git access.
  Personal OMP patch: candidate assessments use the `reviewer` mission agent.
- `retro`: identifies the current OMP session without `--session` using OMP 18.12.4's nonempty `PI_SESSION_FILE`, then `PI_SESSION_ID` through the existing identity lookup, then legacy host session variables; reports missing identity as an evidence gap instead of choosing the newest transcript, preserving schema, workspace, and containment validation (#29). Session-evidence tests no longer read the host's session stores or identities. Follows `activeLeafId` on any non-session OMP entry with an ID, honors `null` as cleared history, and falls back to the latest self-selecting entry when the target is missing, without reviving an abandoned branch.
- `ship-pr`: hands delegated history readers a written per-commit diff covering roots and every parent, including merge resolutions, with a readable text pass so content that Git attributes mark binary is still screened, and leaves blobs the reader cannot read as text to the delegating session or blocks shipping. Starts the repository's documented **Merge** operation in `docs/agents/merge.md` as soon as the PR is created or updated, monitors CI while the train waits for its gate, and waits for the actual merge, including for post-merge repair PRs. Retains squash merges as the fallback, confirms the PR is merged and reads its actual merge commit SHA before post-merge verification. On OMP with `worktree_finish`, registers the shipping worktree when it differs from the session cwd and signals actual completion once after verified shipping and its report, leaving the real three-choice ask, consent validation, scoped arm, and post-report shutdown to the extension. A selected current cwd worktree is removed and its tab closed only after actual process exit, preserving OMP history; a session in main stays open when shipping another worktree. Eligibility requires the exact MERGED PR head and successful applicable post-merge checks; local branches follow teardown configuration without remote-branch, general process, or container cleanup. Orchestrated workers return evidence without individual offers, readiness, or early branch/worktree deletion. Other hosts and missing-extension paths keep the approved `tern-wt clean` dry run and defer orchestrated cleanup to the coordinator after the run stops. The merge-train watcher also reads each waiting PR's current-head `statusCheckRollup` once per poll through GraphQL and delivers a red check (failure, timeout, cancellation, action required, startup failure, or a failed or errored status) as a `check-failure` event routed like a conflict and sent to the failed-check path, so a train waiting on a red check that never ejects the PR no longer goes unnoticed (#141).
  On every non-worker OMP invocation, registers a scope before shipping, even with an empty owned set, to block automatic finish detection until explicit readiness. In any composed call with an explicitly planned continuation, returns shipping evidence without finish readiness or a cleanup offer until the last requested shipping operation and the end of all run jobs and subagents; a turn ending alone is not proof of completion. A failed registration to an available finish tool blocks shipping and cleanup without selecting the legacy path.
  Follows the caller's narrowed ship-slot scope instead of holding the orchestrator's slot through post-merge verification.
  Registers Merge Train PR ownership in durable state and watches conflict markers outside model turns, routing once per current head to the live shipping session, its coordinator, or a Tern operator notification without treating enqueueing as completion.
  The merge-train watcher counts only the latest run of each check (by name and workflow, or by status context), so a passing rerun no longer reads as red, and excludes the train's own workflow, named by `--train-check-name` (default `Merge Train`), whose superseded runs are cancelled (#146).
  Right before starting the documented Merge operation, and before re-enqueueing after an ejection, fetches the default branch into its tracking ref by name, so a single-branch clone's narrowed fetch refspec cannot leave it stale, verifies both operands, and checks with `git merge-tree --write-tree` that the branch head merges cleanly with that fresh tip; on a conflict it syncs under the published-branch safety rules, resolves through `resolving-merge-conflicts`, reruns the full required gate on the committed merge, pushes, and checks again before enqueueing. The check cannot see conflicts with PRs still ahead in the train, which the train's ejection handling still catches (#85). A behavioral evaluation case covers both enqueue points and a clone whose fetch refspec maps only its own branch.
  Links the commit bodies rule where it commits staged changes, so a body that carries citations or evidence is passed in the form that keeps it and read back before it is described (#130).
  Loads `oss-writing` for the commit and pull request wording only when it is listed among the host's available skills, never attempting a load to find out, so a host without it no longer answers every shipping run with an unknown-skill error; `pr` is still loaded for the body. Behavioral evaluation cases cover a host whose skill list lacks `oss-writing` and a control host that lists it, prepare local default-branch tracking references without network access, and permit inventory-only membership queries without allowing skill-load probes (#104).
  `merge-train-watch.mjs` starts every `gh`, `tern-sessions` and helper command with stdin ignored, so Codex's Linux sandbox cannot turn a successful child into an `EPERM` failure (#111).
  Personal OMP patch: delegated outgoing-history screening uses the `verifier` mission agent.
  Operator alerts from the merge-train handoff use only the Tern notification or the operator's Grok bot, never a macOS notification raised by a script (`osascript`); a shipping worker under `orchestrate` leaves operator alerts to its coordinator (#133).
- `triage`: the redundancy and prior-rejection check sub-agent is stated to need a shell for read-only commands such as `git log`, and launches per the harness contract's rule for a sub-agent that runs commands (#53). The launch instruction states the shell need and names the read-only agent-type trap, with OMP's `scout` as the example, before saying the sub-agent writes nothing, since a parent that never followed the link launched it on `scout` (#60).
  Personal OMP patch: the check subagent uses the `verifier` mission agent.
- `to-spec`: personal OMP patch separates factual draft verification (`verifier`) from independent design critique (`challenger`), adding targeted `security-reviewer` analysis for planned trust-boundary changes. Preserves configured effort and reports each required review's coverage before publication.
- `ideate`: personal OMP patch sends independent refutation to the `challenger` mission agent, leaving grounding exploration unchanged.
- `jury`: personal OMP patch assigns one host seat to `challenger` and remaining host seats to `reviewer`, retains those assignments for fresh review seats, and reports actual established model families without inferring diversity from lenses or agent names.
- `babysit-pr`: personal OMP patch sends follow-up QA to the `qa` mission agent.
  `babysit-state.mjs` starts its `git` calls with stdin ignored, like its `gh` and `ps` calls, so Codex's Linux sandbox cannot turn a successful child into an `EPERM` failure. Its Git helper preserves stderr relay on success and failure and captured error fields (#111).
- `recover-ci`: personal OMP patch sends repair QA to the `qa` mission agent.

## [0.25.2] - 2026-12-04

### Fixed

- `retro`: reads Claude Code sessions that move into a workspace subfolder or nested worktree. Queued messages retain their text, source line, and timestamp. An unreadable queued prompt is reported as a gap.

## [0.25.1] - 2026-11-22

### Fixed

- `implement-spec`: uses an implementable single-session spec issue as its own ticket when it has no children. Larger specs still require a split.
- `ask-supermatt`: routes single-session issues directly to `implement-spec` when the user wants an integration branch.

## [0.25.0] - 2026-11-22

### Added

- `improve-comments`: applies verified comment edits in the requested scope and defaults to the working diff. It traces diff lines to the working file, skips lines whose position cannot be verified, and checks the final edit scope after read-only checks. It preserves the Git index, API documentation, tool directives, and useful rationale.

## [0.24.0] - 2026-11-19

### Changed

- `codebase-design`: defines data contracts, state transitions, validation ownership, concurrent writes, and recovery after duplicate or interrupted execution in a focused reference.
- `implement`: consults the shared state-contract guidance before changing data contracts, state transitions, shared mutable state, or retryable effects. Accepts Linear keys and checks blocker status before selecting work.
- `implement-spec`: starts a fresh worker context for each ticket and gives each worker the same conditional state-contract check as `implement`. Uses native Linear sub-issues and dependency links.
- `code-review`: checks duplicate execution and interruption between durable effects against the intended recovery contract. Requires verified test stores and endpoints before replay, otherwise reports a verification gap.
- `ask-supermatt`: maps implementation flows to the shared state-contract guidance and recovery review, and describes verified examples before mechanical sweeps. Routes Linear users through setup and orchestration.
- `refactor`: verifies complete, runnable manual examples against automation in scratch before applying a mechanical sweep, including coupled declarations and callers.
- `diagnosing-bugs`: checks for the same proven defect at other sites and reruns the original reproduction after all confirmed in-scope fixes.
- `to-tickets`: links GitHub tickets to their GitHub parent as native sub-issues and preserves the parent reference in each ticket body. Creates native Linear children and blocking relations in the configured project.
- `setup-supermatt-skills`: documents how to attach existing GitHub tickets and verify the link before retrying. Adds a Linear MCP template for one dedicated project and a default team.

- `orchestrate`: selects work across teams in a dedicated Linear project and checks linked blockers before dispatch.
- `ship-pr`: verifies explicitly resolved Linear issues after post-merge checks and completes any still outstanding.
- `to-spec`: links published specs to their Linear Wayfinder maps.
- `triage`: uses Linear labels for triage roles and processes external GitHub PRs only when enabled.
- `wayfinder`: uses Linear issue keys, sub-issues, assignments, and dependency links.

### Fixed

- `qa`: accepts Node built-ins in the shared scratch dependency preflight, including built-in-only checks, while preserving package resolution and missing-package failures.
- `retro`: recognizes OMP `skill-prompt` custom messages as user evidence with their original source lines while skipping other custom types and rejecting userless sessions.

## [0.23.0] - 2026-10-18

### Added

- `babysit-pr`: watches one pull request until a human can merge it. It opens the PR when the branch has none and reuses the same PR on every resume, handles review feedback before CI and publishes a fix before replying to its thread, runs follow-up QA before pushing a fix that changes runtime behavior, recovers CI through `recover-ci` without pausing its watch while a rerun runs, updates the branch only when GitHub reports it behind or conflicting, and never merges. Explicit PR URLs must match the selected repository and host before state is bound. Discovery reads every matching PR page, and recovery spends reject unknown kinds before changing state. Follow-up QA fixes only the failures the feedback fix caused: a pre-existing failure outside the feedback is reported for you to decide, not fixed. A gate failure the base already has is reported as inherited, with the base run as evidence, instead of blocking. It fetches and pushes through the PR's own head and base remotes, a contributor's fork included, and merges the fetched base commit rather than a tracking ref a partial clone may lack. A state helper under `.git/supermatt/babysit-pr/` keeps each PR's monitoring window, recovery budget, and handled feedback across resumes, even when two PRs share a head branch name, reopens edited comments and handled threads reopened without comment changes, drops evidence when the head moves, and treats a missing required check as not green. It counts every job of a workflow run, so a passing job cannot hide a failing one of the same name, and a rerun attempt replaces only the attempt before it. Of two reports of one status at the same moment, the failing one stands, whatever their order. It reads required checks from branch protection and every page of branch rules, and on a private repository whose plan has no rulesets, from branch protection alone. It loads its dependencies through the host's skill mechanism. It ends on `ready`, `blocked`, `budget-exhausted`, or `closed`.
- `recover-ci`: diagnoses a failed PR check or post-merge workflow, reruns a supported transient failure, and repairs a repository defect within two repair cycles and one transient rerun, with counters its caller holds. It waits for a rerun to settle unless its caller polls the PR itself, in which case it returns the rerun as soon as it is requested. It runs from the caller's selected worktree and screens working changes and outgoing repair commits for secrets before committing and repeats screening before pushing. It returns its evidence and one outcome and has no merge authority.

### Changed

- `ship-pr`: recovers failed PR checks and post-merge runs through `recover-ci` with the counters from its shipping record. `CI.md` keeps only the post-merge repair: the repair branch, the merge hold, and the follow-up PR. Shares scratch dependency checks without reaching into another skill and performs repair verification through model-invoked skills; scans every outgoing commit for secrets, including values removed in later commits, and repeats screening before repair pushes; scopes GitHub commands and hooks to the selected shipping worktree and skips empty commits on resumed branches. The merge command carries `--match-head-commit <checked-head>`, so a commit pushed after the CI gate is never merged unchecked; the pin was required in a later sentence but missing from the command an agent runs. Reads required checks from the branch endpoint, which answers on every plan, reads every page of the branch rules with `--paginate`, percent-encodes branch names in both endpoint paths, and treats the 403 that rules return on a private repository without a paid plan as no rulesets applying, instead of retrying the protection and rulesets endpoints.
- `orchestrate`: points its ship phase at `recover-ci` and the post-merge repair. Permits only its listed user-invoked worker commands within the explicitly delegated run, preserving approval and safety gates; attaches lane scope and prior evidence to every instruction prompt and uses normal model-side QA and review composition for spec verification; checks every answer form before approval; requires complete spec and ticket verification coverage and retains all review findings; limits worktree-removal approval to worktrees created by the current run; states follow-up verification requirements directly and leaves CI recovery to the explicitly invoked shipping skill; aligns triage answer-round limits and moves worker details behind a direct resource pointer. Runs typecheck and tests after its own lane history edits before advancing, sending failures and their output to the worker through `/fix-findings` before QA or review. Records each history edit and its check result in the friction log. Its fix step answers a choice that `/fix-findings` reports as `pending` or `deferred, follow-up pending` through Answer a question, instead of counting that finding as unfixed and parking the lane.
- `ask-supermatt`: routes shipping without a merge to `babysit-pr`, and names `recover-ci` as the CI recovery both shipping skills share. Preserves same-session implementation for small builds and explains bounded orchestrator delegation; routes raw issues to triage based on readiness rather than authorship; reflects QA, research, and ideation fallbacks when independent delegation is unavailable; documents valid jury votes, independently green tickets, file-free ideation, and coordinator-granted wayfinder claims; corrects the on-ramp count and distinguishes summary loss, context reset, and delegation; qualifies hosted blocking fallbacks and retains migration-map handoffs.

### Fixed

- Skill evaluation: checks the selected cases against both frozen snapshots before any model call, stops when the candidate lacks a selected skill, and records the baseline rows of a skill the baseline lacks as `absent` instead of failing the comparison. A baseline older than the Cursor manifest is accepted: a dry run plans it, and a full run installs it and verifies its plugin discovery against its frozen snapshot before the first model call. Only the candidate must pass the package manifest checks.
- Release policy: keeps ordinary fixes and features under Unreleased with the plugin version unchanged; requires an explicit maintainer release request before a version bump, dated release notes, tagging, or publication.
- Documentation: aligns README verification fallbacks, the ticket glossary's merge-time closure, CI repair data handling, shared Git state storage, and contributor testing and release guidance with the current skills. Agent instructions require related documentation to stay in sync.
- `code-review`: requires runtime artifacts to match the reviewed working-tree source, dependencies, and configuration; handles option-like untracked filenames, rejects diff collection errors, and uses shared scratch containment and dependency preflights; quotes scratch-copy paths and rejects symlinks escaping the copy before editing or execution; includes untracked file contents and staged-content changes in before-and-after repository integrity checks, recursively records ordinary nested Git repositories, rejects linked nested metadata, and isolates Git repository selection from inherited hook environment variables.
- `codebase-design`: bounds alternative-design workers by available capacity and preserves the distinct briefs when only sequential or shared-context work is available.
- `commit`: inspects staged, unstaged, and untracked changes before an initial commit without requiring `HEAD`; enumerates files inside new directories before credential screening.
- `diagnosing-bugs`: preserves the missing-regression-seam exception in its commit checklist; preserves the symptom assertion when comparing against stashed work and treats missing harnesses as inconclusive; requires confirmation of newly discovered test seams before reproduction tests as well as regression tests.
- `domain-modeling`: honors configured glossary, map, and ADR paths, including legacy names, without creating duplicate documentation.
- `fix-findings`: reads each repository's applicable instructions before its first edit. Recommends a follow-up issue for pre-existing defects whose fixes require migrations, a new ADR, or a redesign beyond the branch's change. Reports such a finding as `deferred, follow-up pending` until the caller chooses, creates the chosen follow-up with evidence and the proposed fix and reports the issue it deferred to, or reports the declined follow-up, while keeping branch-introduced defects in scope. A finding left as a choice with no option named or recommended is reported as `pending, <the choice it waits on>` and put to the caller, instead of skipped.
- `grilling`: looks up facts directly when subagents are unavailable and reports the missing independent context; supports explicitly delegated triage decisions without weakening ordinary human-answer or separate approval requirements.
- `ideate`: reports a zero-survivor result without inventing a top pick; preserves deliberate user handoff without treating OMP catalog hiding as authorization; carries file, issue, commit, external, and reasoned provenance into standalone handoffs.
- `implement`: confirms newly reached refactor and review-fix seams; persists accepted decisions to the issue or available specification and carries that evidence into follow-up verification; supports tracker-specific parent-ticket readiness and blocker checks, stops on missing configuration, and retrieves approved migration maps.
- `improve-architecture`: bases repeat-run verdicts on current evidence instead of requiring Healthy after prior changes; supplies host-specific commands when revisiting a candidate.
- `improve-file-structure`: links directly to the Next.js project-structure Markdown reference; uses the RubyGems Markdown reference for gem layout guidance; preserves approved move maps through published specs and fresh-session tickets.
- `improve-tests`: separates Minitest-supported profilers from RSpecDissect and identifies factory cascades from total versus top-level calls; reassesses remaining waste without forcing Lean and distinguishes Bun clock changes from timer advancement; documents stale-cache risks for transforms with external inputs; vets missing tools before recommending them and requires approval before profiling edits.
- `jury`: validates choice membership, confidence bounds, and required fields in both voting rounds; reports an unavailable jury when no blind votes succeed and preserves the blind vote when no review votes succeed; requires checked supporting reasons when review votes resolve tied blind choices.
- `pr`: distinguishes observed results from illustrative tests and reports unavailable before-and-after evidence without inventing execution.
- `prototype`: preserves the original page unless a supported variant is explicitly selected in development; excludes new throwaway routes and their variants from production.
- `qa`: preserves command arguments byte-for-byte when launching terminal scenarios, including trailing newlines; supports fresh-session or current-context verification when subagents are unavailable, with an explicit independence gap; quotes terminal example paths and environment values, and keeps launch scripts inside the run's private scratch directory; creates the base-export directory before extracting a comparison build. Runs a same-family CLI fallback in an isolated disposable copy when a fresh subagent cannot start, with no tracker access and Codex writes excluded from `/tmp` and the inherited `TMPDIR`. A bundled helper write-protects only the copy's own regular source files, including a file reached through a linked directory inside the copy, refuses to run when a listed link resolves outside the copy, including chains with a missing final target, and keeps uncommitted deletions in a separate manifest. It removes an earlier run's manifests before it starts, so a refused preparation or one that cannot list the repository leaves none for the check to pass on, and its check exits 2 when its manifest cannot be read. The check reports a source or deletion it cannot read as an `unreadable` difference, instead of exiting with a stack trace and no difference line, and detects changed executable bits without rejecting intentional write protection. After the reader finishes, it checks the copy's sources and deletions, and the skill checks the real tree with the trusted repository snapshot helper, including staged changes and binary content, reporting any change as a failure of the QA run.
- `refactor`: records the committed baseline after characterization tests and checks only subsequent test changes; includes staged test edits in the frozen-test check; handles whitespace and option-like filenames in the hotspot line-count recipe; runs affected tests before editing and distinguishes pre-existing failures from regressions.
- `research`: supports fresh-session or direct research without waiting for a nonexistent background worker.
- `resolving-merge-conflicts`: scopes staging to conflict resolutions and preserves unrelated work; permits whole-file staging only when no unrelated edits share the file and checks the staged delta before continuation; handles only active merges or rebases and stops before editing standalone conflict markers.
- `retro`: restricts child transcript evidence to the active parent branch and reports unresolved associations; searches normalized session evidence without delegation when necessary and reports the missing independent reader; accepts verifiable Claude Code, Codex, and OMP exports outside discovery roots; matches exact session identity, rejects escaping child symlinks, and excludes malformed or unreadable inactive OMP children without discarding valid active evidence; stops discovery at each candidate's first complete identity while fully validating selected transcripts; follows nested OMP children without an arbitrary depth limit and retains nested Claude tool-error content, with regression coverage.
- `setup-supermatt-skills`: preserves existing PR and MR triage preferences when regenerating tracker configuration; fetches every GitHub and GitLab listing page and required comment page; checks GitLab authors against inherited and invited project membership before classifying external MRs, keeping failed or incomplete lookups unknown; retains metadata for attention ordering and reporter replies, and defines implementation-child readiness and blocker resolution for GitHub, GitLab, and local tickets; honors label-reset answers and preserves configured, legacy, and custom domain paths; defines session-owned claims granted serially by one coordinator when trackers lack exclusive acquisition.
- `tdd`: preserves bytes outside exact mutation replacements, rejects missing separators, and prints baseline build and test diagnostics; limits cleanup guarantees to the test process group and documents detached-process ownership.
- `teach`: supports resource research without subagents while retaining only the shortlist in the lesson.
- `to-spec`: preserves the review brief and authoritative decision records through fresh-session or self-review fallbacks; discloses missing independent review before publication; uses canonical local or hosted map references; stops on missing configuration and publishes approved migration maps as path requirements.
- `to-tickets`: requires every published expand, migrate, or contract ticket to remain independently green; requires the canonical readiness role even with a custom label override; stops on missing configuration and links each migration ticket to its authoritative move-map rows.
- `triage`: preserves full issue and PR metadata, including attention-discovery ordering and reporter activity, uses host-specific invocation, and reserves space for truncation markers with a fallback for descriptions without a word boundary; stops on missing configuration and keeps bug rejections out of the enhancement-only knowledge base; records bounded delegated decisions while keeping unavailable facts, out-of-scope choices, and separate approvals unresolved.
- `wayfinder`: checks named ticket eligibility before claiming and classifies out-of-scope answers before resolving them; requires exclusive session ownership or grants from one recorded coordinator before work; defers glossary and ADR writes until HITL answer confirmation while allowing ticket claims, throwaway prototypes, and prerequisite Task work; bounds research and challenge workers by available capacity, supports sequential or direct work, and keeps tracker resolution with the coordinator; maintains additions, pruning, and graduated fog after chart-time research; keeps AFK ticket resolution independent of human confirmation.
- `writing-for-agents`: documents the bounded orchestrator exception without changing skill invocation policies; loads the shared harness contract directly in the skill-writing branch.

## [0.22.0] - 2026-10-17

### Added

- `setup-supermatt-skills`: writes and documents `docs/agents/cross-model.json`, preserving valid rerun settings and collecting only the selected adapters' supported model and effort values.

### Changed

- Harness contract: validates repository peer settings, keeps `auto` on hardened Claude and Codex adapters, requires runtime confirmation for explicit Cursor and OMP calls, and defines capability-aware fallback and reporting.
- `code-review`: applies the repository peer policy to readers and validators, supports four explicit adapters with their actual isolation limits, keeps process output streams separate, prepares the external validator's complete evidence bundle, and makes `host-only` avoid every external peer subprocess.
- `jury`: applies the same repository peer policy to vote and review seats, keeps process output streams separate, uses host seats on fallback, and reports configured adapter details and exact failures.
- `ask-supermatt`: routes setup, review, and jury through the repository peer policy.

### Fixed

- `codebase-design`: loads both references required for alternative-interface design directly from the main skill.
- `refactor`: replaces the missing *Out of the Tar Pit* reference with a working PDF.
- `retro`: resolves OMP XDG session roots and persisted active-leaf markers using OMP's current layout and replay semantics.

## [0.21.0] - 2026-10-15

### Added

- Plugin packaging: ships a versionless Cursor manifest beside the Claude Code and Codex adapters, keeps the canonical flat 39-skill tree, and retains it in release projections.
- Harness contract: defines human invocation, model-side composition, capability fallbacks, explicit-only limits, and active-model family resolution for Claude Code, Codex, Cursor, and OMP.

### Changed

- `ask-supermatt`: routes all user-reachable flows with Claude Code, Codex, Cursor, and OMP invocation forms and four-host orchestration guidance.
- `code-review`: selects an installed Claude or Codex peer from authoritative active-model family metadata instead of the harness name, and makes no cross-family claim for unknown metadata.
- `jury`: uses the shared active-model resolver and labels an unverified external seat without claiming model-family independence.
- `orchestrate`: adds Cursor workers, keeps Cursor and OMP model IDs provider-safe, uses native skill notation, and preserves authoritative Herdr session references.
- `grilling`: adapts to each host's live question capability and uses chat when none is available.
- `ideate`: uses host question capabilities and fresh read-only exploration contexts without assuming a named subagent type.
- `prototype`: uses host question capabilities and reports when fresh independent context is unavailable.
- `setup-supermatt-skills`: uses native host questions or the same choices in chat.
- `improve-architecture`: uses host question capabilities and fresh read-only exploration contexts.
- `improve-tests`: removes the Claude-only limitation, uses native multi-select and plan approval when available, and requires explicit chat approval otherwise.
- `refactor`: uses native plan approval when available and explicit chat approval otherwise.
- `to-tickets`: requests fresh read-only exploration without assuming a named subagent type.
- `writing-for-agents`: points skill dependencies and invocation policy to the shared four-host contract.
- `codebase-design`, `commit`, `diagnosing-bugs`, `fix-findings`, `grill-me`, `grill-with-docs`, `handoff`, `implement-spec`, `implement`, `improve-file-structure`, `ship-pr`, `tdd`, `to-spec`, `triage`, `wayfinder`, and `what-would-you-do`: replace literal Skill-tool and two-host command assumptions with the host skill mechanism and applicable four-host invocation forms.

### Fixed

- `retro`: normalizes failed tool results and verified Claude Code, Codex, Cursor, and OMP session evidence, preserves distinct failed retries with identical output, follows only the active OMP branch, includes verified child and compaction records, validates every parent and child transcript against the requested workspace, and fails closed on malformed or mismatched transcripts.
- Plugin validation: checks matching Claude Code, Codex, and Cursor package names, the single version authority, canonical skill discovery, and directory projection coverage.

## [0.20.2] - 2026-10-15

### Fixed

- `research`: makes the caller save missing cited reports from completed research, read them back, and return the saved path before declaring completion.

## [0.20.1] - 2026-10-14

### Fixed

- `code-review`: supplies complete, nonce-delimited text evidence on stdin to both peer CLIs on every platform, including validators, so blocked shell reads do not prevent review. Keeps source-reading tools available and distinguishes missing evidence from command failures and successful process exits.

## [0.20.0] - 2026-10-12

### Added

- `orchestrate`: supports local Markdown queues alongside GitHub issues, with feature-scoped ticket identity and blockers, spec verification, shared tracker ownership, and closure after GitHub PR merges.

### Fixed

- `wayfinder`: starts research only from the unblocked, unclaimed frontier and keeps prototype decisions out of implementation while planning.
- `implement`: blocks readiness until every review axis completes, P0/P1 findings are fixed, and remaining findings are fixed or explicitly accepted by the user.
- `tdd`: stops on failed backups, preserves recovery copies after failed restores, applies explicit timeouts to the unchanged baseline, and corrects the Go mutation example.
- `qa`: isolates terminal sessions from inherited `TMUX`, supports quoted launch paths, and removes unused launch scripts after rejected starts.

## [0.19.1] - 2026-10-11

### Fixed

- `setup-supermatt-skills`: uses the current GitLab issue-list JSON option and paginates GitHub native child issues.
- `dependency-vetting`: distinguishes unverified registry claims from independently verified metadata.
- `ideate`: queues frame tasks within host worker capacity and reports when independent verification is unavailable.
- `improve-architecture`: uses the shared `codebase-design` deletion test.
- `improve-tests`: permits the documented setup-only renderer stub exception while retaining real adapter smoke tests.
- `jury`: queues both voting and review seats within available capacity without dropping seats for scheduling limits.
- `prototype`: checks file-URL storage support and provides explicit export/import when storage is unavailable.
- `qa`: propagates failed terminal captures through polling and declares the terminal driver's prerequisites.
- `retro`: verifies session identity before selecting a transcript instead of assuming the newest file belongs to the current session.
- `ship-pr`: checks external CI even when Actions is disabled and requires configuration evidence before declaring that no CI applies.
- `tdd`: declares mutation-runner prerequisites and retains failure diagnostics under `test-failed` until the caller verifies the intended assertion.
- `teach`: describes lesson HTML entry files and the shared assets required when exporting them.
- `triage`: includes the supporting inspection in the example brief's no-change claim.
- `writing-for-agents`: limits description-removal claims to Claude Code and explains cross-host restrictions through invocation policy.

## [0.19.0] - 2026-10-09

### Changed

- `ship-pr`: diagnoses CI failures, permits two verified repair cycles and one evidence-backed transient rerun per shipping operation, and verifies post-merge workflows through follow-up repair PRs without weakening merge gates.
- `orchestrate`: carries CI recovery evidence and budgets across sessions, holds further merges while default-branch recovery is unresolved, and parks only after recovery stops or another shipping blocker remains.
- `ask-supermatt`: routes shipping through bounded CI recovery and post-merge verification.

## [0.18.1] - 2026-10-08

### Fixed

- `qa`: preflight scenario-required browser capabilities, verify actual viewport dimensions and network-log access, and permit another available driver for blocked checks while retaining driver-specific evidence.
- Maintenance guidance: retire confirmed stale skill links owned by this checkout after removals or renames; relinking alone does not remove them.

## [0.18.0] - 2026-10-08

### Added

- Maintainer tooling: Codex behavioral comparisons with isolated fixtures, pinned source and corpus evidence, independent outcome checks and explicit semantic adjudication; native plugin discovery and resource parity checks against the release projection. Claude runtime coverage remains pending.

### Changed

- `research`: distinguishes observed facts, inferences, and recommendations, checks contrary evidence and material versions, and treats retrieved instructions as source text.
- `handoff`: preserves checked-state evidence, failed attempts, blockers, user stops, existing authorization, and one next action, with mutable-state rechecks for the receiver.
- `implement-spec`: assigns shared mutable resources before parallel dispatch and verifies independently evolving provider/consumer boundaries against one owned contract.
- `orchestrate`: carries verified resource ownership across lane dispatch, parking, and worker restarts, separately from the ship slot.
- `to-spec`: identifies contract ownership and boundary verification where components evolve independently, retaining shared types for atomic builds.
- `diagnosing-bugs`: adds bounded, correctness-first performance comparisons and a sequential state-overwrite example that checks the complete action sequence.

## [0.17.0] - 2026-10-05

### Added

- `implement-spec`: adapts upstream v1.3.1's whole-spec workflow to native parallel subagents, isolated ticket worktrees, and one integration branch. Serializes merges, checks the combined spec with QA and code review, keeps issues open until the default-branch merge, and preserves worker evidence before cleanup.

### Changed

- `ask-supermatt`: routes whole-spec builds to `implement-spec`, recommends retrospectives after bug fixes and before clearing context, and points missing test seams to `improve-architecture`.
- `domain-modeling`: triggers on codebase terminology discussions and edits to existing ADRs as well as new domain decisions.

## [0.16.0] - 2026-10-05

### Added

- `orchestrate`: supports OMP hosts with same-harness workers, `/skill:name` prompts, the shared Codex phase model policy, and a launch-only overlay that keeps restarts fresh. Retains native transcript paths for retrospective evidence and handles visible multi-question forms and safe plan execution approvals.

### Changed

- `ask-supermatt`: routes unattended work from OMP, documents its skill notation, and points to the shared Codex/OMP phase policy.

## [0.15.1] - 2026-10-04

### Fixed

- `orchestrate`: reserves orchestration numbers held by live workers and retained worktrees, and checks execution permissions before accessing Herdr, GitHub, or Git metadata.
- `qa`: reads large diffs in bounded windows within each tool response's combined output limit, recovering truncated ranges before continuing.

## [0.15.0] - 2026-10-04

### Added

- `improve-file-structure`: assesses file organization, stops when the layout is healthy, and designs a behavior-preserving migration plan for `/implement`, with source-backed guidance for TypeScript, Go, Python, and Ruby.

### Changed

- `ask-supermatt`: routes file organization work to `improve-file-structure` and distinguishes it from architecture and code-level refactoring.

## [0.14.2] - 2026-10-02

### Fixed

- `ship-pr`: keeps the active worker's worktree through merge verification and reporting, leaving cleanup until the worker exits. Scratch hook runs require dependency resolution and runtime startup preflight before pushing.
- `orchestrate`: stops workers before removing their worktrees and makes fast-forward pulls independent of the user's rebase default.
- `code-review`: requires dependency preflight before scratch execution, with a shared Node/Bun resolution check that detects lost ancestor dependencies without executing packages.

## [0.14.1] - 2026-10-02

### Fixed

- `qa`: keeps reports, scenarios, screenshots, and raw evidence in the OS temporary directory, including caller handoffs. Saving or committing QA artifacts in the repository requires an explicit user request. Cleanup retains cited evidence in its temporary location. Follow-ups reuse unaffected evidence and check the fixes and adjacent regressions. Browser runs reuse verified previews and working drivers, preserve startup details, and stop only their own processes.
- `code-review`: handles exhausted host-reader slots with queued readers or an explicit same-family CLI fallback. Reader and validator prompts distinguish writable scratch execution from read-only review, send write-dependent reproductions to the host, and report permission failures as execution gaps without weakening the CLI sandbox. Follow-ups review changes since the previous reviewed commit and reuse valid checks and builds; test-only fixes keep existing browser QA.
- `tdd`: runs affected-seam tests and scoped lint/typechecks during cycles, then the repository's full required gate for completed work. Several cycles can complete one behavior, and unchanged checks can be reused without bypassing repository rules or hooks.
- `implement`: commits completed behaviors rather than every TDD cycle, runs missing or invalidated gate checks once, passes working preview details to independent QA, and carries prior reports into bounded fix verification.
- `orchestrate`: keeps QA and review results across worker restarts and uses follow-up verification for fixes. Retrospectives report candidates without automatically applying them, editing external sources, or creating lessons PRs.
- `ask-supermatt`: describes focused TDD cycles, bounded verification follow-ups, and report-only orchestration retrospectives.

## [0.14.0] - 2026-10-02

### Changed

- `orchestrate`: selects Codex models by phase, using `gpt-6.1-sol` at medium effort for implementation and QA and `gpt-6-astra` at high effort for verification, triage, review, fixes, refactoring, and retrospective work. Codex implementation defers review to a fresh Astra session. The `ask-supermatt` router describes this selection.

### Fixed

- `orchestrate`: reads the visible viewport while a worker is active and captures history only after it settles. A history read that returns `agent_not_idle` switches to the visible viewport and continues, so a recoverable read-mode mismatch no longer parks a lane.
- `qa`: checks browser profile, socket, and local-server access before driving scenarios. Archived base builds use private dependencies and generated caches, and a base comparison starts only after its normal screen renders.
- `code-review`: scratch copies retain regular files and symlinks while excluding runtime sockets and device files, so sandbox restrictions on special files no longer fail the snapshot.

## [0.13.0] - 2026-10-02

### Added

- `orchestrate`: supports Codex hosts with Codex workers in every lane and phase. Workers follow the host harness, use `$name` skill prompts in Codex with literal shell quoting, and read session transcripts from the selected harness's own storage. Codex workers retain their configured model and reasoning effort; Claude Code keeps its phase-specific models and efforts. An unknown host or a missing CLI stops setup, and a failed launch never switches harnesses.

### Changed

- `ask-supermatt`: routes unattended work from either Claude Code or Codex and states that workers use the host harness.

## [0.12.2] - 2026-10-01

### Fixed

- `grilling`: uses native Codex question tools (`request_user_input`, or `request_user_input_async` when exposed and permitted) and Claude Code's `AskUserQuestion` before falling back to chat. Rounds respect the selected tool's lower question limit, native questions still work in a round that also needs chat, and open questions use free text where supported. The smallest option remains available while the recommendation comes first in native dialogs. An asynchronous call returning, a preselected option, a timeout, or a cancellation does not settle a decision.
- `wayfinder`: applies `grilling`'s question-delivery rules to every direct choice and confirmation, including the smallest-version check, the clear-route handoff, and the final answer choice. Human decisions stay in the main conversation and require the user's answer before recording or resolving a HITL ticket.

## [0.12.1] - 2026-09-30

### Fixed

- `code-review`: a host reader copies the whole tree into its scratch directory with `rsync -a --exclude .git`, so a trigger build finds the files the diff never names, such as an embed. Every host reader gets the same fixed prompt, which names that copy as the place to run a trigger or a mutation, since a reader told only to leave the repository unedited mutated the live tree while the others read it. The host saves `git status` and `git diff HEAD` before the readers start and compares them once they finish, and stops on a difference. The `codex` peer writes its progress log to `$DIR/<axis>.peer.log`, so a validator run in the foreground no longer prints hundreds of kilobytes. A validator rejects a finding with a command only when that command ran the finding's exact trigger, since a mutation that tested one half of a claim dropped a real finding about a test that cannot fail. The Adversarial brief counts a value that a store, a file, or another writer accepts as a concrete trigger even when the UI refuses it, since a reader dropped a real panic from a stored value as speculation.
- `implement`: each question about a review finding opens with the code it concerns (`file:line`) and what the choice changes, so the user can pick an option without asking what it means. Each answer the user gives is posted on the issue, so a later QA, refactor, or ship session reads the decision and does not ask again. When two criteria of a ticket cannot both hold, it asks the user which one wins before it writes code, since a conflict resolved in silence came back as a review finding and the same question. It fixes review findings only from the report that ends on the verdict line, since an agent that fixed from one reader's `.peer.md` skipped validation and the report twice, fixed a bug only in part, and later listed a fixed finding as open. Its final message names every finding code of each review with the commit that fixed it or the question that asks it, since a finding left neither fixed nor asked surfaced only when the user asked for it. It also quotes the verdict line of each review, since an agent that went from the readers' output straight to fixes never printed the verdict and later said no review had run.
- `qa`: `tui.sh` refuses to run until `TMUX_TMPDIR` is set, and `TERMINAL.md` exports it to the run's own directory, so another session that stops the shared default tmux server no longer stops a QA run. The `C-c` check types `sh $DIR/run.sh` in place of a command line, which a `PATH` that holds a space breaks. `tui colors` prints each run of text with its foreground color, so a QA run checks a color without writing its own parser for `capture-pane -e`. Clean-up stops each tmux session with `tui stop`, since the run's server exits with its last session and a guard blocks `tmux kill-server`. `tui resize` resizes the window and prints the screen once the redraw settles, so a size sweep needs no `sleep`. `TERMINAL.md` judges the fit on a raw `tmux capture-pane`, since the `[U+XXXX]` icon names of `tui show` widen a row past its border. A result that contradicts a sentence of the request is a fail, also when that sentence calls the path unchanged or out of scope, since a run filed a raw store error on a save the request called unchanged as a concern and passed.
- `refactor`: reads each issue the target's commits reference, with its comments, through `docs/agents/issue-tracker.md` before it lists any finding, and drops a finding that a comment already settled, so it does not ask again what the user answered during `implement`.
- `ship-pr`: removes the session's own worktree and merges in one shell call from the main checkout, since the next call would otherwise start in a deleted directory. It reads each issue the branch commits reference with its comments, through the tracker's Read an issue operation, so the PR body and the report use the triage brief and do not ask again what triage settled.
- `triage`: a brief that adds a guard on stored data names every path that loads a stored value and writes it back (a copy, a new version, a migration) and what each does with a value stored before the guard, since a brief that checked only the input path said the app's own saves never reach the guard, and review found three that did.

## [0.12.0] - 2026-09-30

### Changed

- `ship-pr`: after the merge, closes each still-open issue the branch commits reference, through the tracker's Close operation, so the tickets waiting on it become workable. It also puts an untracked tool-state directory (such as `.codegraph/`) in the root `.gitignore`, as `commit` does, and calls `pr` and `oss-writing` as two Skill tool calls.
- `implement`: never closes an issue itself. It leaves each issue open, says the work is ready to ship, and leaves the close to the merge step, since its old wording said both "close" and "close only once merged".
- `ask-supermatt`: says `/ship-pr` closes the issues it finishes, and no longer names `architecture-review`.
- `diagnosing-bugs`: on its own, fixes every verified review finding at every severity, as `implement` does, not only P0 and P1.
- `jury`: the Codex seat runs with the same hardening as the `code-review` peer (no user config, apps, plugins, or approval escalation), and a Codex host is detected from `CODEX_SANDBOX`, `CODEX_SESSION_ID`, or `CODEX_THREAD_ID`.
- `orchestrate`: gives the real reason triage gets five answer rounds.
- `refactor`, `improve-tests`: name the skill in a Skill tool call in quotes, like every other skill.

### Removed

- `architecture-review`: deprecated in 0.9.0. Use `improve-architecture`.
- `wizard`: deprecated in 0.6.0, with no replacement.

## [0.11.0] - 2026-09-30

### Changed

- `orchestrate`: the argument is now the number of parallel lanes, not a cap on merged issues: `/orchestrate 3` works the first three workable issues at once and runs until the queue is empty. Each lane has its own herdr pane (the first right of the orchestrator, the rest stacked below it) and its own git worktree under `.claude/worktrees/`, and restarts its worker in place, so the layout holds. Before it ships, a lane rebases onto the default branch, one lane at a time; conflicts go to `resolving-merge-conflicts`, followed by a new QA pass. A lane that hits a stop condition parks with its own notification while the others go on.

## [0.10.0] - 2026-09-30

### Changed

- `code-review`: every axis now has two readers, a sub-agent and the other model family (`codex` from Claude Code, `claude` from Codex), given the same prompt. A finding both readers raise at the same severity is tagged `[both]` and counts as confirmed; every other P0 to P2 finding is validated by the family that did not raise it, every rejection names its evidence, and the reviewer checks that evidence before it drops the finding. Each axis heading names the readers that finished it, and an axis is incomplete only when neither did. The Adversarial brief adds security, public contract, migration, reliability, and concurrency checks for the surfaces the diff touches, sibling-path drift, and stand-in checks that run in a different context from production. The test check adds flaky and mirror tests, and the validator adds memory safety and cryptography as protected subjects. The peer runs at high reasoning effort, and the `claude` peer's inlined files sit between nonce-marked lines. Claude Code is detected by `CLAUDE_CODE_CHILD_SESSION`, since IDE extensions set `CLAUDECODE` in their terminals and a Codex session there picked itself as the peer. The smell baseline, refactor check, and test check move to `STANDARDS.md`, loaded only for the Standards prompt.

## [0.9.1] - 2026-09-30

### Changed

- `qa`: draws scenarios from named test heuristics (data attacks, CRUD with follow the data, a chained flow) and checks a list of never-and-always invariants after each one. It judges results with the FEW HICCUPPS oracles as well as the request, confirms each write at its store and after a restart, and saves evidence as tool output. Before it records a fail, it isolates, maximizes, and generalizes it, and labels it introduced or pre-existing against the base build. It ends with one exploratory charter, and its report names what was not covered and any concerns. When the session wrote the change, QA runs in a fresh subagent. `BROWSER.md` adds an isolated profile, waits after each action, a ban on script-made states, dialog handling, forced offline, slow, and error states, dark mode, and two tabs. `TERMINAL.md` adds pasted text and two instances on shared state.

## [0.9.0] - 2026-09-30

### Added

- `orchestrate`: works through a repository's GitHub issues unattended, from a herdr pane in Claude Code. For each issue it opens fresh worker sessions for `triage`, `implement`, `fix-findings`, `refactor`, `ship-pr`, and `retro`, answers their questions and dialogs itself, verifies each spec with `qa` and `code-review` once its tickets close, and notifies you only when the queue is done or it needs you. It sends each skill as `/supermatt:name` from the installed plugin, since a bare `/code-review` there runs Claude Code's bundled review, and as `/name` when the skills are linked. Its issue picker runs on Bun, or on Node.js when Bun is missing. Moved from svyatov/agent-toolkit.
- `refactor`: refactors at method, file, or project scope without changing behavior. It assesses first and stops when the code is clean, drops a finding that removes an indirection a planned issue needs, and writes missing characterization tests through `tdd` before any edit. Moved from svyatov/agent-toolkit.
- `improve-tests`: cuts a test suite to the tests that catch real bugs and its run time to the minimum, from a timed baseline. Moved from svyatov/agent-toolkit.
- `improve-architecture`: replaces `architecture-review`. It maps the structure before it looks for friction, visits every module in the map, and requires every new element to pay for itself, then grills and designs the chosen candidate with `codebase-design` and hands a plan with a migration strategy to `/to-spec` or `/implement`. The HTML report is gone. Moved from svyatov/agent-toolkit.
- `commit`, `ship-pr`, `fix-findings`, `what-would-you-do`: commit on the current branch; commit, push, open a PR, and squash merge on green CI; apply the findings of the last review or check; and explain an open question with a recommended answer. Full-named versions of agent-toolkit's `/c`, `/cprw`, `/fa`, and `/ww`, which orchestrate's workers call.
- `jury`: puts a hard decision to a panel of 3 or 5 subagents, one on `codex` when it is installed, and returns one verdict with the dissent and a first action. Moved from svyatov/agent-toolkit.
- `dependency-vetting`: verifies a package is authentic before anything installs, adds, or recommends it. Moved from svyatov/agent-toolkit.

### Changed

- `qa`: `tui.sh press` sends keys as `keys` does, then prints the screen once it stops changing, and exits 1 on a screen that keeps changing. `TERMINAL.md` names it for a key whose result draws at once, since QA passes timed their reads with 31 fixed sleeps against 4 `tui wait` calls, and wrapped `keys; sleep; show` in helper functions a hook blocked. Cleanup types each scratch directory's path out, since `rm -rf "$(cat /tmp/qa-dir)"` was denied in two passes.

### Deprecated

- `architecture-review`: use `improve-architecture`. The stub names the replacement, and SuperMatt 0.10.0 removes it.

## [0.8.2] - 2026-09-29

### Changed

- `triage`: when the maintainer delegates ("I am away"), every point that waits for direction takes the recommended option and records it as a decision, follow-up issues included. When verification disproves a statement in the issue body, triage corrects the body, or opens the brief with the correction when an outside reporter wrote it, so a later PR does not repeat the false claim. `AGENT-BRIEF.md` adds Checked claims: a brief line that says nothing needs to change, or that a case cannot happen, names the check that proved it, and each Key interfaces line is read against every decision, so a brief no longer covers only the case that was reproduced.
- `implement`: when a slice's own checks are the lint and the full suite, the commit goes on that same call, so the two checks do not run twice in a row. A review fix that changes behavior now gets its own review of the fix commits after QA, since a fix can carry a new bug that QA cannot reach. Each finished slice is committed as it lands, since the old single commit at the end carried a whole ticket (583 lines) past five atomic-commit reminders. The branch off the default branch is made before the work starts, since a commit on `main` reached the repo's branch hook only after the lint and the full suite had run.
- `code-review`: the peer's `prompt.md` is written with the diff path and the binary path already in it as absolute paths, so the agent no longer writes a placeholder and then edits the file in place with `sed`. When the diff changes what a selector, query, or condition matches and the spec asks for unchanged behavior, a reviewer runs the old and new forms on the same input before calling them equivalent, and reports an equivalence it did not run as `unverified`. A finding's `file:line` is the file's own line, from the `+` side of the hunk header, since reviewers cited `diff.patch` lines past the end of the file.
- `qa`: a driver script waits on text with `tui wait` after each step, since a fixed `sleep` read the screen before startup or a sync had drawn it. For a refactor, the expected result is the base build's screen: both builds run from folders with the same name and the same seeded state, and only a per-run value such as a clock is masked before the captures are diffed. The base build comes from a `git archive` export, since a dependency install in a `git worktree` ran the old commit's `prepare` script and replaced the main checkout's git hooks. `tui.sh keys -l TEXT` types TEXT as literal text, since an agent reached for `-l` twice in one pass and `keys` typed the flag into a path prompt.
- `tdd`: a cycle is green only once the project's lint and typecheck pass too, since a lint first run after the last cycle returned nine findings at once.
- `setup-supermatt-skills`: the GitHub tracker template resolves a bare `#42` with one `gh api` call that reports issue or PR, since the old `gh pr view` first step failed on every issue number.

## [0.8.1] - 2026-09-29

### Fixed

- `qa`: `tui.sh keys` escapes a `;` at the end of a key, which tmux reads as its command separator even after `-l`, so a SQL statement such as `BEGIN IMMEDIATE;` reaches the program whole. `TERMINAL.md` says to write it as `'\;'` in a raw `tmux send-keys`.

### Changed

- `implement`: when the reviewer proposed a fix for a finding that goes to the user as a question, one option is that fix in the reviewer's own words.

## [0.8.0] - 2026-09-29

### Added

- `qa`: a bundled `scripts/tui.sh` drives a terminal program in tmux. `start` launches it from a script, so no long command line is typed into the pane, with tabs as spaces and a pane that outlives it. `wait` polls until the expected text shows, with a time limit, and prints the screen without its blank rows and with icons named by code point, and `gone` polls until text leaves the screen. `keys` pauses after `Escape`, so a Bubble Tea app does not read the next key as Alt+key, and sends a key that starts with a dash as text instead of a tmux flag, and `show` and `stop` do the rest, so a QA pass no longer needs fixed sleeps or shell functions of its own. The skill names the one `tui` function to call it by, which zsh runs where a command stored in a variable fails. Cleanup deletes `$DIR` by its literal path and is done only when `tmux ls` lists none of its sessions, and a blocked cleanup is reported as leftover state, so a stale session no longer reaches the next QA pass. A layout is judged to fit by the frame's right border at the pane's edge, since tmux clips a row that is too wide and counting a row's characters cannot find it.

### Changed

- `code-review`: the Duplicated Code smell also flags a new hunk that repeats a function already outside the diff, and reports how many copies the codebase holds in total, and the wait for the Adversarial peer runs in short sleeps, so its completion notice is not held behind one long sleep. A P2 or P3 that quotes its line counts as verified without the validator, so it stays in the open findings until it is fixed.
- `implement`: every question to the user about a review finding lists its options with their costs and ends on a recommendation, so the user can answer with an option code. Every check runs bare, during slices too, so no filter after it can hide a red exit status.

## [0.7.3] - 2026-09-29

### Changed

- `implement`: a verified review finding the agent judges not worth fixing goes to the user as a question with its reason, so every finding ends fixed or asked.
- `qa`: a terminal capture names each Nerd Font icon by its code point, through a one-line `ruby` filter, so icons can be told apart.

## [0.7.2] - 2026-09-28

### Fixed

- `qa`: QA writes the diff to `$DIR/diff.patch` and reads that file, so a shell hook that shortens terminal output no longer truncates it. Before it launches a program that redraws the screen, it runs `stty oxtabs`, so captures carry spaces instead of tabs. It launches a terminal program with `exec` in a pane that stays after exit, so a crash leaves its last screen for capture and later keys no longer reach a shell prompt, and it reads the exit status from `#{pane_dead_status}`.

## [0.7.1] - 2026-09-28

### Fixed

- `qa`, `implement`: QA reports its fails to the caller and files, comments on, and labels no issue, so a fail in unmerged work goes back to `implement` to fix, not to the tracker as a ticket.

## [0.7.0] - 2026-09-28

### Added

- `qa`: QA a change in the running program before code review. It writes a scenario for every requested behavior and every user-reachable path the diff changes, drives a terminal program through tmux and a web app through a browser tool, and reports each scenario as pass, fail, or blocked with the evidence it observed. A terminal program runs every scenario in a big (215x60) and a small (80x24) terminal, gets its environment on the typed command, since the session's login shell rebuilds `PATH`, and a scenario that measures widths turns tabs into spaces with `stty oxtabs` first.

### Changed

- `implement`: QA runs on the committed work before `code-review`, in a fresh sub-agent that gets only the fixed point, the spec, and the earlier fails. Each fail is fixed test-first until QA passes, and review fixes that change behavior get QA again before anything closes. The `code-review` report no longer ends the turn: fixing its findings follows in the same turn.
- `diagnosing-bugs`: the fix passes `qa` against the bug report before it is reviewed, and a fail goes back to Phase 3. Its upstream licenses move from `CREDITS.md` into a `NOTICE` file.
- `tdd`: `mutate.sh` moves its exit cleanup into one function, with no change in behavior. A test now checks that an interrupted run stops TEST, restores the target, and removes its backup. The upstream license moves from `CREDITS.md` into a `NOTICE` file.
- `code-review`, `codebase-design`, `grilling`, `ideate`, `pr`, `qa`, `retro`, `setup-supermatt-skills`, `to-questionnaire`, `to-tickets`: each scans clean with skillspector, with no change in behavior. Upstream licenses move from `CREDITS.md` into a `NOTICE` file, credit links point at the upstream skill's directory, and sentences the scanner misread are reworded.

### Fixed

- `setup-supermatt-skills`: the domain docs it writes say ADRs live in `docs/adr/` once the first one is written, so an agent in a repo without ADRs no longer runs `ls docs/adr` and gets an error.

## [0.6.4] - 2026-09-27

### Fixed

- `code-review`: the diff now includes untracked files, uncommitted work on the default branch reviews against `HEAD` without asking, and requirements settled in the conversation count as a spec source.
- `diagnosing-bugs`: the review's P0 and P1 fixes follow in the same turn as the aggregate, and a debug probe that prints nothing is checked for placement before its output channel.
- `grilling`: a question's disputed premise is settled with direct evidence before the decision goes back to the user, and a round holds no question another question in it would answer or reshape.
- `ideate`: the Take it further prompt keeps the `grill-with-docs` command even though that user-only skill never appears in the skill listing.
- `implement`: the frontier pick takes only `ready-for-agent` tickets with code left and stops when none remain, and the lint runs after every green tdd cycle and review fix.
- `prototype`: the throwaway branch is pushed when the repository has a remote, and UI prototypes outside the browser get a flag, a key, and a PROTOTYPE bar in place of the web switcher.
- `retro`: a regular file under the home directory is checked for a sync from a repository before it is called hand-edited, and the transcript search starts from a tested `jq` query for failed tool calls.
- `setup-supermatt-skills`: Step 3 prints every draft before asking whether to write the files.
- `tdd`: code the change needs behind an unconfirmed seam waits for that seam to be confirmed, and mutation covers every file the run changed.
- `triage`: the issue or PR is read with the tracker config's own read command, after reading that config in its own call.
- `wayfinder`: the challenge runs before any confirmation and goes to the user as one question, and repository files a resolution changes are committed without asking.

## [0.6.3] - 2026-09-27

### Fixed

- `tdd`: `scripts/mutate.sh` kills a mutation's TEST, and every process TEST started, after `-t SECONDS` (by default five times the unchanged run plus a minute), and reports it `timeout`. A mutation that made the code loop forever used to hold the batch until the test runner's own timeout, and left a child of the runner spinning after it. The script now needs `perl`.

## [0.6.2] - 2026-09-27

### Fixed

- `to-tickets`: a ticket's Seams list every seam from the spec's Testing Decisions that one of its acceptance criteria crosses, so a ticket with a UI criterion names the UI seam too.

## [0.6.1] - 2026-09-26

### Added

- `PRIVACY.md`: SuperMatt collects nothing itself, and the policy lists each skill that passes data to another tool or service. `plugin.json` links it as `privacyPolicyUrl`.

## [0.6.0] - 2026-09-26

### Deprecated

- `wizard`: deprecated with no replacement. Its template is gone, and the skill is now a stub that says so. SuperMatt 0.7.0 removes it.

### Fixed

- `diagnosing-bugs`: the human-in-the-loop template reads each answer straight into its variable, so it no longer builds a shell command from the user's answer.
- `tdd`: the mocking reference's hard-to-mock example no longer reads an API key from the environment, which the Claude plugin directory held as a credential leaving the machine.
- The plugin ships its logo as its icon and sets `displayName` and `keywords` in `plugin.json`, so the Claude plugin directory lists it as SuperMatt with its own icon.

## [0.5.10] - 2026-09-26

### Fixed

- `tdd`: a mutation batch running in the background needs the working tree left alone until it exits, since `mutate.sh` rewrites each target in place and restores it from a copy, so an edit made meanwhile is lost or skews the results.

## [0.5.9] - 2026-09-26

### Fixed

- `retro`: a hook rule is found through the hook's own tool (its usage text, or a subcommand that prints the ruleset), so a retro no longer searches the home directory by content, which holds every session transcript and times out.

## [0.5.8] - 2026-09-26

### Fixed

- `code-review`: with no fixed point given on a branch other than the default branch, the review diffs against the default branch and says so in one line, and asks only on the default branch itself. Fixture files for the Adversarial axis are written with the file-writing tool, the shell kept for `mkdir`, `git`, and `ln`, so a hook that blocks shell redirects does not stop the setup.
- `implement`: lint runs with typechecking after each slice of work, so a lint failure no longer waits behind a full test suite at commit time.
- `tdd`: an equivalent mutation of code that has to stay is a listed survivor, with the input that could not tell it apart, and the mutation check is done when every mutation is red or a listed survivor. A mutation that removes a loop or recursion guard runs under the test runner's own time limit, and its timeout counts as red.

## [0.5.7] - 2026-09-26

### Fixed

- `pr`: the template's headings and labels are in sentence case (`Merge danger`, `Blast radius`), so a PR body passes a sentence-case heading check.
- `retro`: the sub-agent transcripts sit in the directory named after the session file, which after a resume differs from the session ID the environment reports.
- `tdd`: a mutation that keeps a name in use writes `x + 0` in place of a self-assignment `x = x`, which a vet step such as `go vet` reports `broken`.

## [0.5.6] - 2026-09-26

### Fixed

- `code-review`: the same-model fallback for the Adversarial axis leaves its scratch state under the review's temp directory for the final step to delete. A cleanup `rm` can stop on a permission prompt, and the validator needs that state to rerun a trigger.

## [0.5.5] - 2026-09-26

### Fixed

- `code-review`: the diff is written once to a file in the review's temp directory and every sub-agent reads that file, since a shell hook can shorten a diff printed to the terminal. A reviewer reads a file the diff adds from the diff itself, and reads surrounding context by line range. The same-model fallback for the Adversarial axis may write scratch state under the review's temp directory to run triggers, which the read-only peer cannot.
- `implement`: a verified review finding whose cause lies outside the repo goes to the user as a question with a recommendation, like one whose fix would reverse the spec.
- `retro`: a candidate that edits a file outside the repo names that file's source first, so it never proposes a hand edit to a file a tool generates.
- `tdd`: a large mutation batch runs in the background, since BUILD and TEST run once per mutation and dozens of them can outlast the shell tool's time limit.

## [0.5.4] - 2026-09-26

### Fixed

- `tdd`: after a `broken` mutation, the mutation runner prints a hint on stderr: when the build rejects a name the mutation left unused, keep it in use with `false && cond`.

## [0.5.3] - 2026-09-26

### Fixed

- `code-review`: the peer's program is built before its prompt is written, so the prompt carries the binary's path from the start and is written with the file-writing tool. The aggregate keeps each finding's severity, `file:line`, and quoted line.
- `implement`: every verified review finding is fixed on the branch, at every severity, unless its fix would reverse the spec. A ticket's parent is read only in the sections the ticket points to or the work needs, on every path, not only the frontier one.
- `retro`: the current session's transcript is the newest `.jsonl` in the project's directory, whose name differs from the session ID after a resume.
- `tdd`: the mutation runner first runs BUILD and TEST on the unchanged code and stops with exit 2 when either fails. A TEST that was already red, such as `go test -run A|B` once `sh` reads the `|` as a pipe, no longer reports every mutation red. A build failure or a panic is not red, and a test calling a name that does not exist yet gets a stub that returns the zero value until its assertion fails.

## [0.5.2] - 2026-09-25

### Fixed

- `code-review`: each finding gives one fix. When more than one fits, it recommends one and names the trade-off, so a fix-applying step no longer stalls on an unranked choice.

## [0.5.1] - 2026-09-25

### Fixed

- `to-spec`: the run reads the tracker doc first and fetches the reference through its **Read an issue** command. The fresh-context check also flags decisions that contradict the map's decision record or settle what it never settled. A spec from a `wayfinder` map names the map as its parent, and publishing it links the spec on the map and closes the map.

## [0.5.0] - 2026-09-25

### Added

- `code-review`: a validator sub-agent checks every P0 and P1 before the verdict. It confirms, rejects, or leaves each finding unresolved, and rejects a security, data-loss, or concurrency finding only with a refuting line or test result. A rejected finding moves to its axis's "Dropped by verification" line, so one false P0 no longer blocks a change. The Standards axis gains a test check for behavior no test exercises and for tests that pass with the code broken. The finding rules skip problems a guard already handles and code under a lint-ignore, count a newly relevant unchanged line, and ask each finding to lead with its effect. The Adversarial brief looks for masked failures: a reused sentinel, a swallowed error, a flag the error path never clears (adapted from Every's `ce-code-review`).

## [0.4.5] - 2026-09-25

### Fixed

- `implement`: the run reads the tracker doc first and fetches each ticket through its **Read an issue** operation. A parent it picks from is not read in full. The frontier is the children with an open-blocker count of 0, which **List children** now returns in one call.
- `setup-supermatt-skills`: the GitHub tracker's **List children** returns each child's count of open blockers in one paginated call.
- `retro`: user-global steering, hook rules, and installed skills count as environment. A candidate for a plugin-cache skill names its source checkout, or is marked upstream.
- `tdd`: an equivalent mutation is deleted like unreachable code. Rewriting code so a mutation no longer applies needs its own red case and a new mutation pass. The skill states the mutation file format and puts the files in a `mktemp -d` directory.

## [0.4.4] - 2026-09-24

### Fixed

- `code-review`: the refactor check flags a changed expected value for a behavior the commit still exposes, so a refactor that deletes tests of a removed or now-private subject, or moves them into boundary tests, passes. The temp directory is deleted once the Adversarial axis has a report, so a fallback after a failed peer still has its prompt. The fallback is told to read that `prompt.md`, and is no longer handed a prompt rebuilt by hand.

## [0.4.3] - 2026-09-24

### Fixed

- `code-review`: a peer that already failed in this session on a usage limit that has not reset goes straight to the fallback, instead of being launched again to fail the same way.
- `implement`: when a review asks for structural and behavior fixes, the structural ones are made and committed as `refactor:` first, so the two commits need no untangling afterwards.
- `tdd`: a cycle adds one case, not one test file, so each new case in a table or a script is seen red, since a runner that stops at its first failure hides every case after the first. A case the spec asks for over existing behavior is a characterization test, and counts once the code it covers is broken and it goes red.

## [0.4.2] - 2026-09-24

### Fixed

- `tdd`: the skill gives the command that runs `scripts/mutate.sh`, through `sh`, and the script is executable, so a direct call no longer fails with "permission denied".

## [0.4.1] - 2026-09-24

### Fixed

- `code-review`: the peer runs read-only, so the run creates any fixture or setup a trigger needs beside the built program before the peer starts, and names it in the prompt.
- `implement`: the full suite and lint run with the tool's longest timeout, since together they can outlast the default and move to the background.
- `retro`: step 2 dispatches a sub-agent to search every source outside the agent's context (the thread before a compaction and each sub-agent transcript), counts a repeated mistake across all of them, and ends on a completion criterion.
- `tdd`: a mutation keeps every import and variable in use, so a compiler that rejects unused names does not report it broken, and a green mutation gets a test that turns it red or its unreachable code is deleted. The check is done when every mutation is red.

## [0.4.0] - 2026-09-24

### Added

- `tdd`: `scripts/mutate.sh` runs the mutation pass. It applies each mutation alone, restores the file, and reports it red, GREEN, broken (the build step failed) or missing (its text was not found), so a session stops hand-writing that harness.

### Fixed

- `code-review`: the adversarial peer gets the path of a program built from `HEAD` in its temp directory, since a read-only peer cannot build and a binary already in the checkout may predate the change.

## [0.3.8] - 2026-09-24

### Fixed

- `code-review`: the peer runs as its own background shell call with no trailing `&`, so the call's completion notice says when `out.md` is ready.
- `implement`: the repo's lint runs with the full test suite before every commit, and the commit is chained on each check's own exit status, unpiped or under `pipefail`, so a red check stops it.
- `retro`: step 2 names what the agent's own context cannot hold, the thread before the last compaction and the sub-agent transcripts in `<session-id>/subagents/`, as the sources left to search.
- `tdd`: code written ahead of its test counts only once a mutation turns that test red, each branch waits for a failing case that runs it, and a mutation that only panics or fails to compile does not count as killed.

## [0.3.7] - 2026-09-24

### Fixed

- `code-review`: the adversarial prompt carries the test command the session ran and its result, since the read-only peer often cannot build, and the aggregate is printed as its own message with every finding under its axis, also when another skill loaded the review.
- `implement`: on the default branch it creates a branch before it commits, and asked for a parent's next ticket it lists the children through the tracker's **List children** operation and reads the picked ticket in full, opening the parent only where the ticket points to it.
- `retro`: a candidate passes the filter only when it is grounded, naming the moment in the session where the friction showed, with any steering file it cites governing the path the session took.
- `setup-supermatt-skills`: the GitHub tracker template reads an issue or a pull request through `--json`, because a piped `--comments` prints the comments alone without the body, and it adds a **List children** operation for the issues whose `## Parent` section names a parent.
- `tdd`: a behaviour-preserving change reads `characterization.md`, where existing tests are the characterization tests and each refactor step runs the break check (a pure move is checked by diffing the moved lines), and the glossary covers every identifier a change introduces.

## [0.3.6] - 2026-09-24

### Fixed

- `implement`: asked for the next ticket under a parent spec, it takes the first frontier ticket (an open child whose blockers are all closed) and names it, and it closes an issue only once its commits are merged into the default branch.
- `setup-supermatt-skills`: a repo whose glossary is still `CONTEXT.md` keeps that name by default, with a rename offered second and preceded by a reference search; an existing `docs/agents/` file is diffed against its template and its repo-specific lines carried over; and the `domain.md` template states which layout the repo uses.

## [0.3.5] - 2026-09-24

### Fixed

- `to-spec`: a wayfinder map whose destination is already written is read from that destination, with a linked ticket fetched only where it is silent, and the template names the durable paths a spec may cite (a document it builds on, prior-art tests) in place of banning every path.
- `to-tickets`: a ticket lists only its direct blockers, dropping an edge another blocker already implies.
- `wayfinder`: a Decisions-so-far entry is one sentence of at most 30 words, stated in the template and at the step that writes it, so the map stays a low-resolution index as it grows, and a Notes skill tied to a condition is called when the work meets it.

## [0.3.4] - 2026-09-24

### Fixed

- `diagnosing-bugs`: the HITL script runs in POSIX `sh`, so it no longer needs bash on the user's machine.

## [0.3.3] - 2026-09-23

### Changed

- The plugin description in the Claude Code catalog now matches the README opening sentence.

## [0.3.2] - 2026-09-23

### Fixed

- `architecture-review`: names the `codebase-design` skill without a slash in its own instructions.
- `ask-supermatt`: keeps `/to-spec` specs out of triage along with `/to-tickets` tickets, points the prototype at the issue that asked the question, and sends questionnaire answers to `/grill-with-docs`.
- `code-review`: a refactor check hit is P1, and the issue references it reads no longer list a GitLab merge request.
- `diagnosing-bugs`: records the commit before the fix, commits the regression test and the fix after the full suite passes, and gives `code-review` the bug report, written to a file, as the spec. It fixes and commits verified P0 and P1 findings, and leaves the review to an outer flow such as `implement`. The HITL script is linked as a bundled file.
- `domain-modeling`: the glossary format includes the optional `## Relationships` section.
- `grill-with-docs`: "ADRs" in the description.
- `handoff`: the save-location sentence no longer uses a spaced hyphen as a dash.
- `implement`: works a triaged pull request on its head branch, stops when it cannot push there, and leaves the pull request open. It treats the seams of a refactor or a review fix as pre-agreed, and closes issues once every review axis completed and every verified P0 and P1 finding is fixed. It asks for `/setup-supermatt-skills` when the tracker file is missing, and accepts triaged issues as well as tickets.
- `retro`: its Skill tool call uses the quoted form, and its Codex description drops the trailing period.
- `setup-supermatt-skills`: lists GitLab among the supported trackers, and names every skill that reaches `domain-modeling`.
- `tdd`: a refactor may rename or move a test file, as in `implement` and `code-review`.
- `teach`: sentences that used a spaced hyphen as a dash are rewritten, and learning records point at `MISSION.md` and `TERMS.md` by path, not wiki links.
- `to-spec`: reads the tracker and label files by path, so Codex finds them when setup wrote only `CLAUDE.md`. It asks the user only the seam check and any review finding that needs a decision.
- `to-tickets`: reads the tracker and label files by path. Tickets carry `Status:` and `Blocked by:` lines at the top, in the tracker's format. It takes `ready-for-agent` off the parent spec, then stops and sends the user to `/implement` in a fresh context.
- `triage`: reads the tracker and label files by path, and agrees the seams before every move to `ready-for-agent`, including a quick override, so agent briefs record them. Its queue leaves out specs, tickets, and `wayfinder` issues, and briefs no longer assume GitHub.
- `wayfinder`: reads the tracker file by path, works each ticket by its type, and claims and resolves through the tracker's operations. It builds non-code prototypes itself, sizes tickets to the smart zone, and hands a finished map to `/to-spec`.

## [0.3.1] - 2026-09-23

### Fixed

- `code-review`: no longer claims the `claude` peer runs on the default model; `--safe-mode` keeps the user's model selection.
- `ideate`: frame agents get their assigned frames (the fourth takes three), and the Scope question goes through the harness's multiple-choice tool when it has one.
- `wizard`: GitHub variables are a named destination, and the static trace checks every `set_var` name against a `vars.*` reference.
- `triage`: a quick override to `ready-for-agent` on a PR writes the agent brief that state requires.
- `tdd`: the call-count red flag covers internal collaborators only, so a retry-count test at a system boundary no longer contradicts it.
- `prototype`: a logic demo that checks persistence uses `localStorage`, since it has no server.
- `writing-for-agents`: says hosts shorten or drop descriptions when the skill listing overflows, instead of claiming they always stay loaded.
- `grilling`: a round whose questions all have short options goes through the harness's multiple-choice tool when it has one.

## [0.3.0] - 2026-09-23

### Added

- `ideate`: generates grounded ideas through six frames, has a fresh subagent try to refute each one, and writes the ranked survivors to `docs/ideation/`, each with a prompt that takes it into `/grill-with-docs` in the form the session was invoked with. Adapted from Every's `ce-ideate`.

### Changed

- `architecture-review`: renamed from `improve-codebase-architecture`, because it reviews the codebase and changes no code; run `/architecture-review` (Codex: `$architecture-review`). It assesses the codebase first and writes no report when it is healthy. It finds hot spots by change count over the last year, skips modules that are shallow by design, and names friction with the `codebase-design` red flags. Cards state the deepened module's responsibility and what stays out, and carry a **Tackle later** prompt. It ends by handing the settled refactor to `/to-spec` or `/implement`, gives Codex forms, declares its git and network needs, and sends the report file to a remote user.
- `ask-supermatt`: renamed from `ask-matt`, to match the project name; run `/ask-supermatt` (Codex: `$ask-supermatt`). It tells plugin users to type `/supermatt:name`, keeps a picked `architecture-review` candidate in that skill, and gives the real reason the prototype detour uses `/handoff`.
- `code-review`: adds an **Adversarial** axis that runs through `codex` from Claude Code and `claude` from Codex (adapted from Every's `ce-code-review`), P0-P3 severities with quoted lines, a verdict, and a refactor check on `refactor:` commits. The diff includes uncommitted changes.
- `codebase-design`: defines information leakage and adds a red flags reference (adapted from Luke Ramsden's `software-design`). It leaves the codebase survey to `architecture-review`, and deletes superseded tests in their own commit.
- `diagnosing-bugs`: asks what the user tried, rules out the environment and uncommitted work, fixes nothing until the causal chain has no gaps, and fixes at the source with no bundled refactor. It escalates after 2-3 dead hypotheses or 3 failed fixes, and a bug-class checklist seeds its hypotheses (adapted from Every's `ce-debug` and Superpowers `systematic-debugging`). It writes the regression test through `tdd`, reviews the fix with `code-review`, and sends design findings to `/architecture-review`.
- `domain-modeling`: each context's ADRs number on their own.
- `grilling`: offers the smallest option first and asks at most four questions a round, only ones that change what gets built.
- `handoff`: reports the handoff file's absolute path.
- `implement`: fetches its issues, references them in commits, passes the spec to `code-review`, and closes each issue once the review is clean. The full suite runs before every commit. Refactors keep behavior: characterization tests through `tdd` in their own `test:` commit, test files untouched in `refactor:` commits, and review fixes that change behavior go test-first.
- `pr`: reads the glossary from the `docs/agents/domain.md` layout.
- `prototype`: asks its logic-or-UI question as a choice, indexes `UI.md`, and keeps the prototype on a `prototype/<name>` branch with a pointer even before an issue exists.
- `research`: writes where its caller asks, and does the work itself when it already runs as a subagent.
- `retro`: drops candidates the code or docs already cover, adds a **Drift** category, tells duplication from no-ops, names where session logs live, and says "context pointer".
- `setup-supermatt-skills`: always writes the triage label vocabulary, and records the template operations for an "Other" tracker. The GitHub template creates missing labels and reads the frontier from the sub-issues endpoint. The local tracker gains Close, a `Category:` line, an inbox, and keeps `wayfinder` decisions in `decisions/`.
- `tdd`: checks that a test goes red for the reason it names, counts a cycle green only on the full suite, ends with a mutation check, and flags change-detector tests (adapted from Superpowers `test-driven-development`). It adds a characterization reference, defines a seam as `codebase-design` does, treats seams in the spec or issue as confirmed, and sends a bug with an unknown cause to `diagnosing-bugs`. `mocking.md` allows in-memory adapters at owned ports.
- `teach`: format files use the same names as `SKILL.md`.
- `to-spec`: checks the draft in a fresh-context sub-agent before it publishes (adapted from Every's `ce-doc-review`), takes a `wayfinder` map or issue reference, and records the agreed test seams.
- `to-tickets`: explores the codebase in a subagent, gives each ticket its seams, and uses the tracker's Blocking operation.
- `triage`: uses one `.out-of-scope/` format and puts the AI disclaimer at the top of its templates.
- `wait-what`: uses `TERMS.md` in a `teach` workspace.
- `wayfinder`: names the smallest version before it charts, has a subagent argue for the smallest answer, and tracks **Added so far**. A map is done when the first working version can be built. Research subagents run in their own worktrees, and their tickets are claimed and resolved.
- `wizard`: lists the GitHub variables it set.
- `writing-for-agents`: scopes "zero context load" to Claude Code, and keeps shared reference files inside the plugin root.

## [0.2.1] - 2026-09-23

### Changed

- Every skill declares `license: MIT` in its frontmatter, so a skill directory copied on its own keeps its license.
- Instructions to run a user-invoked skill also give the Codex form (`$name`), and `ask-matt` notes it once.
- `resolving-merge-conflicts`, `retro`, `triage` and `teach` hand their heavy reading to a sub-agent.
- `wizard` declares its bash requirement in `compatibility`, and its template no longer assumes a setup done in a browser.

### Fixed

- `implement` commits before it runs `code-review`, so the review sees the new work.
- `setup-supermatt-skills` lists external PRs through `gh api`, because `gh pr list` has no `authorAssociation` field, and it maps the `bug` and `enhancement` category labels too.
- `pr` keeps its credits in flat `metadata` keys, as the spec requires string values.
- `ask-matt` describes `/compact` as continuing the same conversation.
- `improve-codebase-architecture` and `to-questionnaire` examples now follow their own rules.

## [0.2.0] - 2026-09-23

### Added

- `retro` (user-invoked): review a finished coding session and suggest changes to the agent's environment. Imported from mattpocock/skills.
- `pr` (model-invoked): the shape of a pull request body. Imported from mattpocock/skills, with the `show-me` MIT notice in its `CREDITS.md`.

### Fixed

- `ask-matt` no longer says the `diagnosing-bugs` post-mortem hands off to `improve-codebase-architecture`.
- `domain-modeling`: the `GLOSSARY-MAP.md` example now opens with a `# Glossary Map` heading.

## [0.1.0] - 2026-09-23

### Added

- Claude Code and Codex marketplaces for the plugin and its 25 engineering and productivity skills.

[unreleased]: https://github.com/svyatov/supermatt/compare/v0.25.2...HEAD
[0.25.2]: https://github.com/svyatov/supermatt/compare/v0.25.1...v0.25.2
[0.25.1]: https://github.com/svyatov/supermatt/compare/v0.25.0...v0.25.1
[0.25.0]: https://github.com/svyatov/supermatt/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/svyatov/supermatt/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/svyatov/supermatt/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/svyatov/supermatt/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/svyatov/supermatt/compare/v0.20.2...v0.21.0
[0.20.2]: https://github.com/svyatov/supermatt/compare/v0.20.1...v0.20.2
[0.20.1]: https://github.com/svyatov/supermatt/compare/v0.20.0...v0.20.1
[0.20.0]: https://github.com/svyatov/supermatt/compare/v0.19.1...v0.20.0
[0.19.1]: https://github.com/svyatov/supermatt/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/svyatov/supermatt/compare/v0.18.1...v0.19.0
[0.18.1]: https://github.com/svyatov/supermatt/compare/v0.18.0...v0.18.1
[0.18.0]: https://github.com/svyatov/supermatt/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/svyatov/supermatt/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/svyatov/supermatt/compare/v0.15.1...v0.16.0
[0.15.1]: https://github.com/svyatov/supermatt/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/svyatov/supermatt/compare/v0.14.2...v0.15.0
[0.14.2]: https://github.com/svyatov/supermatt/compare/v0.14.1...v0.14.2
[0.14.1]: https://github.com/svyatov/supermatt/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/svyatov/supermatt/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/svyatov/supermatt/compare/v0.12.2...v0.13.0
[0.12.2]: https://github.com/svyatov/supermatt/compare/v0.12.1...v0.12.2
[0.12.1]: https://github.com/svyatov/supermatt/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/svyatov/supermatt/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/svyatov/supermatt/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/svyatov/supermatt/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/svyatov/supermatt/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/svyatov/supermatt/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/svyatov/supermatt/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/svyatov/supermatt/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/svyatov/supermatt/compare/v0.7.3...v0.8.0
[0.7.3]: https://github.com/svyatov/supermatt/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/svyatov/supermatt/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/svyatov/supermatt/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/svyatov/supermatt/compare/v0.6.4...v0.7.0
[0.6.4]: https://github.com/svyatov/supermatt/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/svyatov/supermatt/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/svyatov/supermatt/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/svyatov/supermatt/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/svyatov/supermatt/compare/v0.5.10...v0.6.0
[0.5.10]: https://github.com/svyatov/supermatt/compare/v0.5.9...v0.5.10
[0.5.9]: https://github.com/svyatov/supermatt/compare/v0.5.8...v0.5.9
[0.5.8]: https://github.com/svyatov/supermatt/compare/v0.5.7...v0.5.8
[0.5.7]: https://github.com/svyatov/supermatt/compare/v0.5.6...v0.5.7
[0.5.6]: https://github.com/svyatov/supermatt/compare/v0.5.5...v0.5.6
[0.5.5]: https://github.com/svyatov/supermatt/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/svyatov/supermatt/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/svyatov/supermatt/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/svyatov/supermatt/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/svyatov/supermatt/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/svyatov/supermatt/compare/v0.4.5...v0.5.0
[0.4.5]: https://github.com/svyatov/supermatt/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/svyatov/supermatt/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/svyatov/supermatt/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/svyatov/supermatt/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/svyatov/supermatt/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/svyatov/supermatt/compare/v0.3.8...v0.4.0
[0.3.8]: https://github.com/svyatov/supermatt/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/svyatov/supermatt/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/svyatov/supermatt/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/svyatov/supermatt/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/svyatov/supermatt/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/svyatov/supermatt/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/svyatov/supermatt/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/svyatov/supermatt/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/svyatov/supermatt/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/svyatov/supermatt/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/svyatov/supermatt/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/svyatov/supermatt/releases/tag/v0.1.0
