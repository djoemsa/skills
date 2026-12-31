---
name: git-workflow
description: Manage Git branches, isolated checkouts, atomic commits, local integration merges, and explicitly authorized pushes during coding work. Use when a task changes files in a Git repository or asks for GitHub actions.
---

# Git workflow for Codex tasks

Keep work reviewable and recoverable. Follow project-specific branch and commit rules where they
exist; use these defaults when the repository does not define its own workflow.

## Start from a safe branch or checkout

1. Inspect the repository root, current branch, remotes, and `git status --short` before changing
   branches or files.
2. Preserve user changes. Do not checkout, reset, stash, clean, or overwrite a dirty tree until
   the existing changes are understood and a safe path is clear.
3. Use a branch the user or project named when one exists. Otherwise create a task branch from the
   repository's actual base branch. Fetch first when a remote base is available and the network
   action is allowed. Never assume the base is `main`.
4. Use separate worktrees and unique branches for concurrent writers. Do not let two workers edit
   the same checkout or branch at once.

## Make atomic local commits

- Commit independently correct logical units as they are ready. Keep a commit small enough to
  review and revert without leaving the code obviously broken.
- Stage explicit paths after inspecting the diff. Do not use `git add .` or `git add -A` as a
  shortcut.
- Follow the repository's commit format. If it has none, use a concise Conventional Commit message.
- Check the intended branch and staged diff immediately before committing. Do not amend a commit
  that has already been pushed or rewrite history as cleanup.
- Keep generated output, credentials, local settings, and unrelated user changes out of commits.

## Integrate worker branches

The orchestrator owns integration. After the worker report, check branch and changed paths,
then integrate worker commits into the task branch for review. Keep commits intact unless the repository
has a different required convention.

Resolve conflicts by reading both sides and combining their intent. Do not resolve a whole file
with `--ours` or `--theirs`. Inspect auto-merged files that both branches changed. After integration,
check for conflict markers, unresolved paths, lost commits, and changes outside the task scope;
run the checks required by the task and project.

Require a fresh reviewer's PASS in `review.md`, passing required checks and the active planner's
DONE in `decision.md` for the same integrated task SHA and unchanged base. Then merge the completed
task branch into the repository's actual base branch locally. Confirm the base branch and working
tree are safe first. If the base moved, conflicts need a decision, or project policy forbids this,
stop at the task branch and report why. Do not merge a GitHub pull request, enable auto-merge, or
delete a branch without explicit authorization.

## Push only when authorized

Local commits and the post-review local merge are the default. Push only when the user explicitly
asks or has clearly authorized that push as part of the task. Confirm the remote and destination
branch before the first push. When pushing is authorized, push coherent completed task-branch
checkpoints as the work progresses instead of waiting to batch every commit at the end. A task-
branch push does not authorize pushing the local base branch after the merge. Never force-push or
push to a protected/default branch unless the user explicitly authorizes that exact action and
project policy permits it.

Creating or editing a pull request, commenting, publishing screenshots, and merging a pull request
are separate external actions. A push authorization does not authorize those actions.

## Close out

Report the branch, local commits, merges, and pushes that actually occurred. Check `git status`,
the current branch, and the commit range. If no push was authorized, leave commits local and say
so. Do not describe an unpushed commit as published.
