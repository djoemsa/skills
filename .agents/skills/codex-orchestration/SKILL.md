---
name: codex-orchestration
description: Coordinate and monitor isolated Codex CLI sessions through planning, implementation and independent review. Use only when the user requests this workflow or the active project's instructions enable it. Never use native Codex subagents.
---

# Context-isolated Codex orchestration

The orchestrator tracks progress and routes files. Only the task's planner may resume its own
Codex thread. Start every other worker and retry in a new thread and process. Never use native
subagents, fork a thread, or pass conversation transcripts. Workers execute only their assigned
role, even when global instructions would normally start orchestration.

## Discover a run before routing work

At orchestrator startup in an enabled project, inspect only task IDs, goals and phases under
`.orchestration/runs/` in the primary checkout. Workers skip discovery. For a continuation,
including a short "resume" prompt, use the named run or the single unambiguous match.
Ask which task if ambiguous. If records are missing or damaged, reconcile surviving state
and files before proceeding. Never create a replacement run for a resume request.
Leave unrelated runs alone. Apply recovery only to the matching continuation or interruption.
For a new request proceed directly to task routing. For a legacy run without a checkpoint,
reconstruct a provisional handoff from state.json, status.md and verified checkout facts.
Mark unknowns explicitly. Confirm ambiguous scope or phase before launching workers.

## Choose direct work or orchestration, then route skills

First judge the task size and risk. For a small, self-contained, routine or miscellaneous task,
the orchestrator does the work directly. Do not start a planner, implementer, reviewer or other
worker just to handle a quick edit, answer, lookup or simple check. Use isolated worker sessions
for substantial, risky, long-running or genuinely parallel work where context separation improves
honesty or saves useful context.

For substantial work, the orchestrator remains the progression owner and routes the relevant
specialist skills at the point they apply. Read the selected skill's full `SKILL.md` before
following it, and include its relevant requirements in the worker's brief when that worker owns
the stage. Use only applicable skills; do not turn every task into every workflow.

- Use `git-workflow` whenever coding work needs branch, checkout, commit, integration or push
  decisions. Check its rules before changing Git state.
- Use `setup-codebase-harness` when a project lacks a clear, repeatable way to inspect, run or
  verify its code, or when the task specifically improves that harness.
- Use `new-loop` for a requested recurring workstream. Resuming an existing run alone
  does not trigger loop setup.
- Use `agent-context-audit` when auditing or improving `AGENTS.md`, agent rules or supporting
  instructions across a codebase.
- Use `e2e-screenshots` when browser E2E execution, visual verification or ordered screenshot
  evidence is part of the request or acceptance criteria.

Do not delegate small steps just because a skill exists. The orchestrator can apply a relevant
skill directly for small work. For a multi-stage task, route the skill to the role that owns that
stage and keep the planner informed through the normal plan and review files.

## Keep the orchestrator focused on progression

The orchestrator tracks only the task charter, stage, branch/worktree, worker session IDs, report
paths, commit IDs, verification state, and blockers. It should not absorb project source, long
test output, or worker reasoning unless needed to resolve a concrete issue.

The planner owns repository exploration and the implementation plan. Send it the user's goal and
project location in a fresh session. The planner returns verified project facts, acceptance
criteria, risks, and an ordered plan. The orchestrator records the result and routes the next
stage; it does not rewrite the plan from an unverified assumption.

## Start isolated Codex workers

On Windows launch each worker as a native background Codex CLI process from PowerShell.
Use a hidden window, explicit working directory and separate redirected files for stdin,
stdout and stderr. Record the process ID and start time. Do not open a visible console per worker.
On POSIX hosts with tmux, use one detached session per attempt.

Before launching a worker:

1. Check the installed `codex exec --help` for supported flags.
2. Use `--no-subagents` when available and confirm the active configuration does not re-enable
   subagent tools. Do not enable approval or sandbox bypasses.
3. Use `--no-read-memories` when available so a fresh worker does not inherit Codex's saved
   session memories. Shared global/project instructions still apply; provide the task-specific
   facts the worker needs in its own brief.
4. Apply the role defaults below. Verify each exact selector and access route before use; if a
   required model or profile is unavailable, mark that stage blocked instead of substituting.
5. Give the worker a self-contained brief through a task file or stdin. Do not pass the
   orchestrator's conversation transcript.
6. Record the exact command, working directory, model, process identity, output paths, and expected
   completion condition in the task state.

Pass the following argument list to the native launcher. Replace placeholders with verified
values. Redirect the brief to stdin, JSONL events to stdout's file and diagnostics to stderr's file.

```text
codex exec --no-subagents --no-read-memories --model <model> --effort high --cd <worktree> --sandbox read-only --json --output-last-message <report> -
```

Use `workspace-write` only for a worker that must edit its assigned checkout. Select an explicit
model only after verifying that exact model is available and authorized. Check the installed CLI
help before reusing this example on another device.

Before spawning, persist a LAUNCHING entry in state.json with a unique attempt ID, role,
round, checkout, revision, deadline and unique report path containing that ID. Pass this
path to the CLI so recovery can identify a launch even before a PID was saved. Record
RUNNING with PID and start time immediately after launch. Never reuse an attempt path.
Have the background launcher save the actual exit code, attempt ID and finish time to a
private per-attempt file after output closes, independently of the interactive session.

Give each worker a separate report and event log. Use a completion marker only after the process
exits and its output and exit code have been captured. If a helper is used, inspect its behavior
and avoid shell-built commands that can reinterpret task text or paths.

## Keep the Windows workspace quiet

The orchestrator's visible Codex window is for decisions and progression. Keep worker consoles
hidden and redirect verbose JSONL, stdout and stderr to separate files under the task's ignored
`.orchestration/runs/<task-id>/` directory. Do not stream full logs, source dumps, screenshots or
worker reasoning into the visible window. Read bounded excerpts only to diagnose a concrete
failure; leave the complete evidence on disk.

Keep the main Codex conversation quiet too. Do not narrate routine reads, commands, polling or
file operations. Avoid printing whole files, full diffs, command transcripts or worker reports
into the conversation. Inspect only the relevant sections and ask tools for concise results such
as status, counts, check outcomes or a short failure excerpt. Store detailed proof in the task
files and link to it from status. Send a user-facing update only for a meaningful milestone,
decision, failure or blocker, then give a concise final summary. The orchestration record is for
tracking the project; it should not become a transcript of the orchestration mechanics.

Maintain one compact `status.md` per task with the current stage, worker role and state, last
meaningful progress time, next action, blocker if any, and links or paths to the plan, review and
evidence. Update it at stage transitions and meaningful progress, not for every event or timer
tick. Keep `state.json` as the machine-readable record. When reporting to the user, summarize the
current progression and point to durable project files instead of replaying logs. Avoid repeated
no-change status messages while a worker is within its expected window. Continue the scheduled
checks quietly and surface a message when there is progress, a decision, a failure or a blocker.

## Prevent competing orchestrators

Serialize ownership changes, state writes and dispatch with a short exclusive file handle
on a separate persistent `owner.guard` in the run directory (Windows FileShare.None).
Recheck ownership inside the guard and hold it through the operation, including launch
registration. Release the handle immediately afterward, including on error.
Before starting or recovering a run, claim its ignored run directory under the guard.
Write a fresh token and orchestrator session identity to a unique sibling temporary file.
Flush and close it, then atomically rename it to `owner.lock` without replacement
(on Windows use the two-argument File.Move). Only a successful rename grants ownership.
Ignore orphan temporary files. Keep the issued token for this session across commands.
Never adopt a token read from another session's lock. Only the current owner may change run
records or dispatch workers. Check the token before each write or launch. A second session
may inspect progress read-only. Never infer abandonment from elapsed time or a quota error.

For a planned switch, finish saving the checkpoint, release the matching lock and stop.
After an interruption, confirm the previous orchestrator has stopped or the user has
explicitly transferred control. Under the guard verify the expected old token still
matches before archiving the old lock under its unique token without
overwriting an archive, then claim exclusively. If ownership changed or is unclear, stop
and reconcile. Re-read state and reconcile workers after claiming. Release the matching
lock on pause, completion or exit. Workers write only their assigned outputs and never
acquire this lock.

If a legacy lock is empty or malformed, keep the run read-only until the previous owner
is confirmed stopped or the user explicitly transfers control. Under the guard, compare
the lock with the exact bytes inspected earlier. If unchanged and still malformed, archive
it under a fresh unique name without replacement, then claim and reconcile as above.
If it changed, restart ownership inspection. Treat access errors as unresolved ownership.

## Monitor every attempt through completion

The orchestrator owns monitoring from launch through the final decision and integration.
Stay active while workers run. Never end the turn just because a worker launched or ask the
user to run a loop, schedule a check, poll a process or relay a result.

1. Record each attempt's role, round, launch time, process identity, checkout, starting SHA,
   output paths and deadline in `state.json`. Confirm startup promptly. Watch for exit or
   failure immediately and check ongoing work every 5–10 minutes, sooner near a deadline.
   Monitor concurrent workers independently. Continue other ready work between checks.
2. Save the latest check time, last meaningful progress time and a short signal per worker.
   Inspect new completed tool events, report growth, evidence files and, for writers, commits,
   scoped Git status and file modification times. Read-only roles can progress without edits.
   A final report may stay empty until exit. CPU use, process liveness, repeated messages and
   log noise alone never establish progress or extend a deadline.
3. After 30 minutes without meaningful progress, inspect bounded diagnostic excerpts for a
   prompt, authentication failure, quota limit, failed dependency or repeated operation.
   Handle confirmed failures immediately. Preserve long logs on disk.
4. At 90 minutes from launch with a static report, recheck exit and output, verify ownership
   by process ID and start time, then interrupt only the stalled attempt. Confirm it stopped
   before retrying. Preserve partial results and inspect uncommitted work before another
   writer starts. Never treat a timeout or disappeared process as approval.
5. Apply the recovery rules below first. For a resumable same-account planner only,
   ask it for the pending document or blocker. Above 50% request only
   the handoff. Retry every other role in a fresh context with its original inputs and the
   current revision. Never forward partial reviewer conclusions to the next reviewer.
   After interruption, reconcile live processes and recorded exits before relaunching.
   Count retries across restarts. Escalate the same failure twice instead of retrying forever.
6. On exit, verify the captured exit code, expected files, revision and role-specific result.
   A valid FAIL review still goes to the planner. Route the next stage immediately and keep
   monitoring until completion, user cancellation or a concrete blocker prevents further work.

## Model and role assignments

| Role | Codex model | Effort | Session |
| --- | --- | --- | --- |
| Orchestrator | Current selected Codex model | Preserve current setting | Long-lived interactive session; tracks progression only |
| Planner | GPT-6.2 Sol (`gpt-6.2-sol`) | High | One persistent thread per task until handoff |
| Implementer | Luna (resolve its exact Codex model selector or profile) | High | Fresh Codex CLI process |
| Reviewer | GPT-6.2 Sol (`gpt-6.2-sol`), same as planner | High | Fresh process separate from planner |
| Heavy UI implementer / visual reviewer | GPT-6.1 Terra (`gpt-6.1-terra`) | High | Separate fresh processes |
| Security auditor | GPT-6.2 Astra (`gpt-6.2-astra`) | High | Fresh read-only process |
| Separate tester, only when needed | GPT-6.2 Sol (`gpt-6.2-sol`) | High | Fresh Codex CLI process |

The reviewer receives the original task, project instructions, acceptance criteria, and actual
implementation diff. Keep the planner's report and conclusions out of the review brief so the
reviewer can form its own view. If testing is part of review, the reviewer runs the relevant checks
from that fresh session. Launch a separate tester only when independent test execution materially
improves the result.

## Keep role contexts distinct

- **Planner:** read-only repository investigation and plan. No implementation.
- **Implementer:** Luna receives the accepted plan, relevant instructions, allowed scope, and
  necessary files. It implements and commits coherent units; it does not claim checks it did not
  run.
- **Reviewer:** uses the planner model in a new process with the original goal, relevant project
  instructions, actual diff, and acceptance criteria. Do not give it the planner's or implementer's
  conclusions as evidence.
- **Tester:** by default, testing is part of the fresh review session. When a separate tester is
  warranted, use GPT-6.2 Sol at high effort in a new process with acceptance criteria and the
  implementation revision. It runs relevant checks when authorized and reports real commands and
  results.
- **Security reviewer:** use a fresh session for genuinely security-sensitive or high-impact
  changes, using GPT-6.2 Astra at high effort.

- **Heavy UI work:** route substantial visual implementation and independent visual review to
  GPT-6.1 Terra at high effort. Review actual screenshots, not only the worker's written summary.

Use only roles the task needs. The reviewer is deliberately the same model as the planner, but
always runs in a new process with a separate prompt. This provides context separation, not model
diversity. Do not recursively delegate from a worker.

Use separate Git worktrees or branches for concurrent writers. Read-only workers can inspect a
stable revision. Worktrees isolate file changes, but they are not security sandboxes.

## Project files

Create one ignored directory under the primary project checkout for each orchestrated task.
Use a unique task slug. Share absolute paths across worktrees or include only the assigned
file's contents in stdin when the worker cannot access the primary checkout.

```text
.orchestration/runs/<task-id>/
  state.json
  status.md
  NEXT-SESSION.md
  IMPLEMENTATION-STATUS.md
  handoff-01.md
  round-01/
    plan.md
    review.md
    decision.md
  round-02/
    plan.md
```

Create files as needed. Use local Git excludes if necessary. Keep logs private and outside
tracked source. Record the active planner thread UUID, context reading, round, base and task
SHAs, artifact paths, checks, retry counts, blockers and next action in state.json after each
stage. Keep prior rounds and handoffs intact. Check state against Git and files on recovery.

`status.md` is the concise live view for the current orchestrator. `NEXT-SESSION.md` is the
account-neutral checkpoint for a fresh orchestrator and planner. Replace it whenever the safe
next action changes. `IMPLEMENTATION-STATUS.md` is a short append-only history of meaningful
batches and decisions. Keep failed attempts as well as successful ones, with actual revision,
check result and exit code. Do not mirror raw event logs into either Markdown file.

## Checkpoint across Codex accounts

These recovery rules take precedence over normal launch, stall retry and planner handoff.
Use a planner UUID only with confirmed access in the original account. After an account
switch or loss of access, retire that UUID without requiring a final turn from it.

Keep the handoff usable even if the current account reaches its usage limit without warning:

1. Initialize `NEXT-SESSION.md` when the task starts. Refresh it after each coherent implementation
   batch, completed review and planner decision, and before a long or expensive operation or a
   planned account switch. A checkpoint records the latest verified state; it does not wait for a
   quota warning.
2. Include the original goal, phase and active plan/round; checkout, branch/worktree, HEAD and
   dirty-file inventory; last tested implementation and fallback revision; completed and pending
   work; actual checks and exits; paths to plans, reviews and evidence; known failed attempts;
   blocker and exact first safe next action. List active worker process IDs and start times,
   session UUIDs as historical identifiers, output paths, and whether each process was confirmed
   exited. Never present an unverified claim as a checkpoint fact.
3. Append a compact dated entry to `IMPLEMENTATION-STATUS.md` for each meaningful batch or
   decision. Preserve failure and partial results beside later successes. Keep raw logs and
   private evidence in unique ignored artifact directories and record their paths, not their full
   contents, in the handoff.
4. When the user reports a limit or account switch, stop launching work under the old account.
   Capture the handoff immediately. If owned workers are still running, record their exact
   process identity and output paths; verify them from the new account before deciding to wait,
   stop or retry. Never assume a vanished process means success.
5. On recovery read only the compact handoff and state metadata. Check task identity, checkout,
   worktrees, branch, actual base and candidate, staged and unstaged changes, untracked files,
   artifact presence and process identities. Reconcile missing or stale records against disk.
   For LAUNCHING or RUNNING entries, match live commands against the unique report path,
   verify recorded process identities where available and inspect the attempt's exit file.
   Resume monitoring a matching live attempt. Wait for a previous account's live planner
   to finish or confirm it stopped before starting its successor. Validate late outputs
   against the pending step and revision. Keep the old UUID retired. A late decision
   cannot authorize a pending merge under a replacement planner.
   If ownership is uncertain, block conflicting
   launches and never interrupt an unidentified process. A stopped attempt with no reliable
   exit record has UNKNOWN outcome. Inspect partial work before retrying and never promote
   its report as a completed deliverable. Preserve edits and avoid duplicate writers.
   Restore the round, deadlines, retry counts and cycle budget. A switch resets none of them.
6. Enforce phase before launching work. COMPLETE stops. PAUSED requires an explicit resume.
   BLOCKED requires verified resolution. Only ACTIVE advances within recorded authorization.
   For unknown or inconsistent phases, resolve the discrepancy first. A checkpoint grants
   no new permissions. Record ACTIVE after authorized resumption or verified unblock unless
   another stop condition applies. Recheck actual integration and push state before repeating
   either. If the approved merge already landed, record it and reconcile any remaining authorized
   steps without treating that merge itself as a new base requiring another review.
7. Keep detailed recovery in the planner. Resume an accessible active planner under the 50%
   rule. Otherwise launch fresh Sol high with the checkpoint, pending step and paths to the
   active plan, history, latest valid handoff, reviews and evidence. Record its new UUID.
   Have it verify the records and return a brief status and next action. Preserve the current
   round. If a plan was interrupted, finish planning before implementation.
8. Route any unprocessed complete review to that planner, including FAIL. Retry interrupted
   implementation or review in fresh sessions after reconciling prior attempts. Keep recovery
   material out of reviewer briefs. Reuse checks, PASS and DONE only with validated evidence
   for the unchanged base, candidate and reviewed contents. Before a pending merge, DONE must
   belong to the active planner. A replacement planner must assess the valid review and issue
   its own decision. Archive the previous decision and record the issuing planner in state.json.
   Changes invalidate affected
   checks and approvals. Repeat checks, fresh review and planner decision before integration.
   Missing proof never counts as approval. Refresh the checkpoint after reconciliation.

Use this compact handoff shape and fill unknowns as `UNKNOWN` rather than guessing:

```markdown
# Next session — <task-id> — <date and timezone>

Goal — <original user outcome>
Phase — <ACTIVE / PAUSED / BLOCKED / COMPLETE>
Plan — <path, round, batch, pending stage and decision>
Limits — <authorization, deadlines, retries and cycles used/remaining>
Review — <base and candidate SHAs, report and decision paths, verdicts or pending>
Checkout — <path, branch/worktree, HEAD, dirty files>
Last tested implementation — <revision, checks and exits>
Last known good fallback — <revision and verified behavior>
Completed — <observed outcomes>
Remaining — <specific work and unresolved findings>
Failed attempts — <what failed and why it matters>
Active workers — <role, PID/start time, session UUID, output paths, confirmed state>
Evidence — <paths to review, screenshots, logs or other artifacts>
Blockers — <decision or access needed, otherwise none>

## First safe resume action
<one concrete action with working directory and expected result>

Stop when — <acceptance condition or decision boundary>
```

This checkpoint stays in the project directory so changing Codex accounts does not depend on the
old conversation. Because the run directory is ignored, it remains local to that checkout; do not
assume another clone or device has its checkpoint or evidence.

The orchestrator writes the live state, history and checkpoint itself. Replace state.json
and NEXT-SESSION.md individually via atomic sibling-file renames. For each checkpoint,
save state first, append history once per batch or decision, then publish the handoff.
Include the same checkpoint sequence in all three records. On mismatch reconcile the
latest state and attempt files against disk before refreshing stale records. Keep the last valid
copy on write failure. For each worker Markdown deliverable, request the complete document as the
final message. Capture it with `--output-last-message` to a unique temporary path, then publish
it at the assigned path after a successful exit and validation of task, round, revision and
required sections. This works with read-only source access. Missing or stale files cannot
advance the workflow. Keep only status, paths and revision IDs in the orchestrator's context.

## Review and follow-up

1. Start the planner once for the task. It writes `round-01/plan.md` with the original goal,
   scope, starting revision, repository facts, ordered steps, risks and acceptance checks.
2. Give the current plan to a **fresh implementer**. Collect its atomic commit IDs and integrate
   any worker branches into the task branch before final review. Freeze the candidate SHA.
3. Launch a **fresh reviewer** against the full base-to-candidate change. Exclude plans, previous
   reviews, decisions and implementation summaries from its inputs. Have it inspect source and
   write `review.md` with both SHAs, verdict, findings with locations and evidence, check results,
   and gaps. Use a clean checkout without orchestration history for review when possible.
4. Route **every review**, including PASS, to the active planner using the thread rule below.
   The planner reads the actual `review.md`, assesses findings against the goal and writes
   `decision.md` with both SHAs, disposition of each finding, reasons and one outcome.
   - `CONTINUE` means resume that planner for the next numbered round's `plan.md`. Include
     remaining work, fixes and regression checks. Repeat from step 2 with new workers.
   - `BLOCKED` records what is missing. Resolve the blocker before proceeding.
   - `DONE` requires reviewer PASS and all required checks passing on the same candidate.
     Only then use `git-workflow` for the local base merge. Push authorization stays separate.
5. Changes to the reviewed candidate or base invalidate approval. Repeat affected checks and
   fresh review, then return the new report to the planner. Never merge on a worker summary.

## Planner continuity and handoff

Persist the first planner session without `--ephemeral`. Save its actual Codex thread UUID
from the launch output separately from its process identity. Resume only this task's active UUID
from the same project and Codex environment. Never use `--last`. Verify isolation settings
on resume. Use the same native launcher and file redirection with these arguments.

```text
codex exec resume --model gpt-6.2-sol --effort high --json --output-last-message <report> <planner-uuid> -
```

Check current context usage before and after each planner turn using the client's thread
meter or current occupied tokens divided by usable window size. Never use cumulative billing
tokens. At exactly 50% keep the planner. Once usage **exceeds 50%**, give that planner only
one final assignment to write the next `handoff-NN.md` before any further planning or decision.
Include goal, constraints, current round and SHAs, decisions, open findings, remaining budget,
paths to relevant plans and reviews, pending action and any unfinished output.

Validate the handoff, retire the old UUID and launch a fresh Sol high planner with the handoff
and required files. Record its new UUID and continue at the pending step, including reading
any pending review. Repeat at each threshold crossing. If usage cannot be measured, disclose
the gap and allow one substantive turn per fresh planner, then hand off before reuse.
Give the successor its pending assignment with the handoff to avoid rotating without progress.
If the outgoing planner
cannot produce a handoff, report the continuity failure instead of inventing one.

Use `git-workflow` for branch, commit, merge, and push behavior. Use `e2e-screenshots` for browser
evidence. Keep long logs and artifacts on disk; send the orchestrator short status summaries and
paths.

## Keep usage bounded

Default to no more than two concurrent worker sessions and three automated fix/review cycles per
task. Planner follow-ups and required handoffs are part of the task. They neither consume a
fix cycle nor reset the count. Count retries across the whole task. If the work needs more
concurrency or cycles, report the reason and get authorization before expanding the budget. Do not translate
old Command Code turn or invocation limits into Codex quotas; track Codex usage only when the
active client provides reliable data.

## Report the outcome honestly

Use `PASS`, `FAIL`, `BLOCKED`, or `NOT RUN` for applicable checks. A missing tool or unrun check
is not a pass. The final report should summarize progression, actual worker model/session details,
commits and changes, checks, review state, blockers, and usage only when reliable data is
available. Do not claim diverse-model review when workers used the same model.
