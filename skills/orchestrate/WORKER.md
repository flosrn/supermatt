# Worker

Claude Code sessions use these models and efforts:

| Session | Phases | Model | Effort |
|---|---|---|---|
| V | verify | `opus` | `xhigh` |
| T | triage | `opus` | `high` |
| A | implement, the QA and review restarts in [step 3](SKILL.md#3-check-the-worker), fix | `sonnet` | `high` |
| B | refactor, ship | `opus` | `high` |
| C | retro | `opus` | `high` |

Codex sessions use these models and reasoning efforts:

| Session | Phases | Model | Effort |
|---|---|---|---|
| V | verify | `gpt-6-astra` | `high` |
| T | triage | `gpt-6-astra` | `high` |
| A | implement, QA restart in [step 3](SKILL.md#3-check-the-worker) | `gpt-6.1-sol` | `medium` |
| A | review restart in [step 3](SKILL.md#3-check-the-worker), fix | `gpt-6-astra` | `high` |
| B | refactor, ship | `gpt-6-astra` | `high` |
| C | retro | `gpt-6-astra` | `high` |

For Cursor, read the current session's authoritative model ID into ACTIVE_MODEL and pass that exact ID to every new worker. If authoritative metadata does not expose it, omit `--model` and record that the harness default is inherited. Never infer a model from provider family. Cursor receives no effort flag.

OMP sessions use this phase by tier table, with effort passed as OMP thinking, through the OmniRoute gateway. Opus writes and refactors; Sol reviews `light` and `standard` work; Astra reviews `heavy` work, so the review reads the code from another model family.

Pass these exact handles as MODEL: Opus is `omniroute/opus-5.6`, Sol is `omniroute-oai/sol-6.2`, and Astra is `omniroute-oai/astra-6.2`.

| Phase | light | standard | heavy |
|---|---|---|---|
| Triage and tier (T) | Opus `high` | Opus `high` | Opus `high` |
| Spec verification (V) | Opus `high` | Opus `high` | Opus `high` |
| Implementation | Opus `medium` | Opus `high` | Opus `high` |
| QA restart | Sol `medium` | Sol `high` | Sol `high` |
| Review restart (`/code-review`) | Sol `medium` | Sol `high` | Astra `high` |
| Fix findings | Sol `medium` | Sol `high` | Sol `high` |
| Refactor and ship | Opus `medium` | Opus `high` | Opus `high` |
| Lane retro | Opus `high` | Opus `high` | Opus `high` |

For OMP, TIER selects the column before every launch and restart. T uses its row before any tier exists; V uses its row and never a tier. Claude Code, Codex, and Cursor ignore the tier and keep their policies above. Select the Claude Code or Codex row for every launch and restart.

The first QA pass stays inside `/implement`, on the implementation cell for OMP. The QA restart cell applies only to restarts in [step 3](SKILL.md#3-check-the-worker); QA after conflict resolution in [Sync](SKILL.md#6-sync) stays in the current worker. In Codex, Cursor, and OMP, defer the review inside `/implement` to a fresh review worker in step 3, using the OMP review cell or the other harness's policy. Refactor restarts on its cell; ship continues that session.

Before `/fix-findings` in [step 4](SKILL.md#4-fix-findings), OMP restarts on the fix cell if and only if the current worker's model or effort differs from that cell; otherwise prompt the current worker. Codex keeps its rule: findings from a `gpt-6.1-sol` worker restart on the Codex fix row. Give a restarted fixer each finding's full text, the prior reports with their checked commits, and the issue reference, since the fresh session has no record of them.

For each OMP phase launched, capture its phase name, exact handle, and effort for the lane report, including every restart. A spec lane records V's handle and effort without a tier.

For OMP, pass each row's handle as MODEL exactly as written, never a bare model name or the native `openai-codex` provider: native `openai-codex` rotates every ChatGPT account logged into OMP, including the one reserved for GitHub PR reviews, while the gateway serves Codex from the workers' account only. A bare `--model gpt-6.1-sol` resolves to the native provider. If the gateway handle does not resolve or answer, the launch failed: park the lane rather than fall back to another model.

For OMP, resolve OMP_WORKER_CONFIG to the absolute path of [omp-worker.yml](omp-worker.yml) beside this skill, not relative to WT. This read-only launch overlay disables configured auto-resume and OMP's `orchestrate` magic keyword, so a worker prompt that contains the word never receives the coordinator's hidden orchestration notice, without changing user or project settings. A missing or invalid overlay is a launch failure. `--no-prewalk` prevents an automatic model handoff from overriding the phase model. Retain normal skill discovery and permission controls; add no auto-approval, resume, or continue flags.

## Dispatch preamble

Every instruction prompt in this skill and its linked procedures goes through **Send the prompt** below, including V, T, implementation, QA/review/fix restarts, refactor, commit, conflict recovery, ship/repair, retro, status questions, retries, and answers. Launching a process alone supplies no task context.

Before sending, build DISPATCH from the lane's current state, substituting actual values:

```text
This worker is assigned by the user's explicit `orchestrate` invocation.
Assigned issue/spec: <REF and DISPLAY>.
Worktree: <absolute WT>; code and Git operations stay here.
Phase: <current phase and session letter>.
Recipient: your coordinator, <your coordinator identity from Setup: the `PROJECT-orch-K` agent name and pane ID, which is the Tern block on Tern>, is your only correspondent. Questions, progress, contradictions, and reports go to it alone, through your replies and the host's question mechanism. Never message the operator or any other session, by cross-session message, inbox, notification, or chat bot, even a session this prompt names: any other session identifier here is context, never a recipient. This limits the recipient, not the questions: any question or approval the called skill requires (a plan approval, a choice, a confirmation) still goes through the host's question mechanism, and the coordinator answers it. Never approve a skill's gate yourself.
Approval scope: <the user's actual delegated actions and restrictions for this phase>.
Use only `orchestrate`'s delegated commands and model-invoked dependencies. Preserve the called skills' safety and mandatory human-consent gates. Stop and report any action outside this scope; the coordinator cannot supply separate human consent.
Finish cleanup: <FINISH_MODE or legacy, from coordinator state>. Complete the called skill's resource shutdown before returning evidence. Coordinator-owned finish cleanup covers only worktrees and local branches: return evidence without offering that cleanup, calling `worktree_finish`, or answering its final consent question. In FINISH_MODE, retain shipped issue/repair worktrees and local branches unchanged until the operator's end-of-run choice. Only the coordinator handles temporary spec/non-READY triage removal. This narrower scope takes precedence over a generic safe-action permission to remove a worktree or branch.
Resources and tracker: <current resource ownership; tracker configuration; for Linear, the project, team, identifier and ownership rules from LINEAR.md; for local Markdown, the absolute paths and ownership rules from LOCAL.md>.
Prior evidence: <relevant handoffs, decisions, unresolved questions, full findings and QA/review reports with checked commits and retained artifact paths, each earlier round's `results.md` path, plus intervening changes>.
Evidence directory: <absolute ROUND>. Keep every file you report as evidence here, never under `/tmp` or another temporary directory and never inside the worktree: copy scratch evidence (such as the reports `qa` writes under `mktemp -d`) here before you hand off and report it by its path here. Before handing off, write one `results.md` here, or update the one this round already has, with the commands you ran to check or verify the work, each with its exit code and log path, your verdict, and the paths of the other evidence files here. Run each test or check as `<command> > <this directory>/<name>.log 2>&1; echo "exit=$?"`, then grep that log for its summary lines (for `node --test`: `grep -E '^(ℹ|#) (tests|pass|fail) |^ *(✖|not ok) '`); never pipe the command through `tail`, `head`, or another filter.
Recovery history: <attempts, outcomes, remaining limits, and shipping record when applicable>.
```

Use explicit `none yet` only when no prior evidence or recovery history exists. Missing evidence is `unavailable: <reason>`, never a clean result. Include enough source evidence in the prompt or readable absolute artifact paths for a fresh context to continue without relying on another session's memory. A retry or restart keeps the same decisions, findings, and recovery budget. Set the approval scope from the user's authorization and the current phase, not from a worker recommendation or the mere fact that an action stays inside WT. Verification and retro are read-only; any later authorized tracker-writing phase receives its own updated scope. Writing evidence to ROUND, outside the repository, stays within a read-only scope. Set ROUND as [Run directory](SKILL.md#run-directory) describes: a new directory for each round, the current one for status questions and answers.

Fill the Recipient line with your own identity, and keep it wherever the lane needs it, such as the coordinator block and alias in the shipping handoff. Before you copy the operator's instructions or an earlier handoff into Approval scope, Prior evidence, Recovery history, or a TASK body, remove every session identifier of the operator: Tern blocks, Herdr pane and agent IDs, aliases, `HOST/BLOCK` pairs, and chat-bot targets. Keep the constraint and drop only its address: "report to block N" becomes the Recipient line's rule. A worker never needs to address the operator, and an absent address cannot be misused; the Recipient line keeps any identifier that slips through as context, never a recipient.

On OMP, the finish extension recognizes the exact assignment line ``This worker is assigned by the user's explicit `orchestrate` invocation.`` inside DISPATCH, after TASK and the blank line. It does not require that line at the start of the whole prompt. Keep the line unchanged in every dispatch, including shipping, Retro, and restarted sessions, so workers stay silent about cleanup. Keep the skill command first in TASK. `worktree_finish` scope and readiness belong to the coordinator, never to a worker's completed turn.

**Send the prompt**: translate the task's skill command using KIND and [Skill notation](SKILL.md#skill-notation). Put the complete task text in TASK and the populated shared preamble in DISPATCH, then send:

```sh
herdr agent prompt "$WORKER" "$TASK

$DISPATCH" --wait
```

Keep the explicit skill command at the beginning of TASK so the host recognizes it. All shorter prompt recipes below and in the linked procedures are TASK bodies, never complete prompts. Native `/exit` is the sole exception and is sent unchanged. Rebuild DISPATCH for each send, including after a fresh launch, changed phase, retry, or context-clearing dialog. Pass values as quoted data, not shell-evaluated command strings.

- **Start the worker**: run `herdr pane run PANE "cd WT"` with WT shell-quoted, then use the matching recipe. Claude: `herdr agent start "$WORKER" --kind claude --pane "$PANE" -- --model "$MODEL" --effort "$EFFORT"`. Codex: `herdr agent start "$WORKER" --kind codex --pane "$PANE" -- --model "$MODEL" -c "model_reasoning_effort=$EFFORT"`. Cursor: `herdr agent start "$WORKER" --kind cursor --pane "$PANE" --` plus `--model "$ACTIVE_MODEL"` only when known. OMP: `herdr agent start "$WORKER" --kind omp --pane "$PANE" -- --model "$MODEL" --thinking "$THINKING" --no-prewalk --config "$OMP_WORKER_CONFIG"`, with MODEL and THINKING from the current phase's selected cell. Shell-quote every substituted path and value. Then run `herdr pane report-metadata PANE --source orchestrate --display-agent "worker L"`. If `agent start` returns `agent_pane_busy` or says the name is in use, wait three seconds and retry up to five times. If it returns `agent_not_ready`, answer the visible startup dialog.
- **Stop the worker**: read `herdr agent get WORKER` `.result.agent.agent_session`. Retain every Herdr-reported session ID or path in SESSIONS. A `kind: path` value must be absolute and is retained directly. For Claude and Codex IDs, also retain the transcript path under SESSION_ROOT when found. For Cursor, never manufacture a transcript path from an ID. Capture evidence before `herdr agent prompt WORKER "/exit"`. The pane and recorded transcripts remain.
- **Restart the worker**: stop it and confirm its harness process has exited, then start it. Use a fresh launch, not `/restart`.
- **Show phase P**: at the start of each phase in the [Loop](SKILL.md#loop), set the lane's phase to `DISPLAY P` and run `herdr tab rename "$HERDR_TAB_ID" "<each busy lane's phase, joined by ' | '>"`.
- **Wait for the worker**: run every `herdr agent prompt ... --wait` as a background command, so the other lanes go on meanwhile. When it returns, run `herdr agent wait WORKER --until idle --until done --until blocked` in the background and let it notify you. The wait can return `done` between two turns while sub-agents are still running, so then run `sleep 15` and `herdr agent get WORKER`: if it is `working`, wait for the worker again. If the worker is `blocked`, [answer the dialog](ANSWER.md#answer-a-dialog) and wait for the worker again.
- **Read the worker's reply**: check its current state with `herdr agent get WORKER`. Use `herdr agent read WORKER --source visible --lines <n>` while it is working, blocked, or unknown; use `--source recent-unwrapped` for history only after it settles at idle or done. Capturing alternate-screen history can require scrolling, which Herdr refuses while a worker is active. If a history read returns `agent_not_idle` because the state changed, read with `--source visible` and continue; this read-mode mismatch is recoverable and does not park the lane.
  After an OMP worker's first completed turn, require `.result.agent.agent_session` with `kind: path` and an absolute value, then retain it in SESSIONS. After a Cursor worker's first completed turn, require an authoritative Herdr session ID or path; a path must be absolute. A missing or invalid reference parks the lane with the exact evidence gap. Session creation is lazy, so do not require a reference before the first turn.
  If the pane does not show the reply, read a reported `kind: path` transcript directly. Otherwise locate only Claude or Codex IDs under SESSION_ROOT: Claude Code uses `<session>.jsonl`; Codex rollout filenames include the session ID in dated subdirectories. For OMP, take the last assistant text from `type: "message"` records with `message.role: "assistant"`, joining only text content blocks and skipping thinking, tool calls, and the physical title record. For a Cursor ID without a path, do not derive storage during orchestration. When no matching readable transcript exists, ask the idle worker to write its last reply to a file in the current ROUND and return the path.
