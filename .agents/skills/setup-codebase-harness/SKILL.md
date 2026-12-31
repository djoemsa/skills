---
name: setup-codebase-harness
description: Make a code repository easier for Codex to understand, run, and verify. Use when onboarding a repo to agent-assisted development or when the user asks to make a repo agent-ready; inspect first and add only capabilities the repo actually needs.
---

# Set up a codebase harness

Make the repository legible, executable, and verifiable using its existing stack and project
conventions. Scaffolding this harness does not by itself authorize starting services, running
migrations, publishing changes, or opening a pull request.

## Assess the repository

Inspect the current branch, working tree, `AGENTS.md` files, project layout, package manager,
service and infrastructure configuration, existing docs, tests, CI, and scripts. Derive commands,
ports, and dependencies from the repository. Do not copy expectations from a different machine or
branch.

For each area below, decide whether the capability already exists, is missing, or would add little
value. Reuse and extend working infrastructure instead of replacing it.

## Make the repository legible

- Keep root `AGENTS.md` concise: project purpose, important invariants, and a map to the right docs.
- Put durable architecture and domain detail in focused project docs with a useful index.
- Turn important, mechanically checkable rules into existing lint or CI checks only when that
  improves reliability and fits project practice.
- Keep repository truth separate from personal preferences and transient run notes.

## Make the repository runnable

- Preserve existing commands that already start the stack reliably.
- If a one-command launcher would remove real setup friction, scaffold one that fits the current
  host and repository. Use PowerShell on native Windows where appropriate and shell scripts on
  POSIX; do not require Bash, tmux, Docker, or a cloud provider without evidence they are needed.
- Keep migrations, seeding, destructive resets, and other one-time actions separate from ordinary
  startup. Never put credentials in scripts or print them.
- Generate configuration from discovered services, ports, and environment requirements. Do not
  start long-lived services while scaffolding unless the user asked for that.

## Make the repository verifiable

- Map existing unit, integration, and end-to-end checks and their prerequisites.
- If verification is weak and the user asked for an agent-ready setup, propose or scaffold a small
  set of deterministic checks around critical user flows. Keep system-level checks separate from
  module tests where the project structure supports that boundary.
- Add a repository-scoped `.agents/skills/verify/SKILL.md` only when a repeatable per-change
  verification workflow will help. It should use available project tools and preserve user
  authorization for external actions.
- Store screenshots, videos, and traces in a documented, ignored location. Keep sensitive data out
  of evidence.

## Finish with a handoff

Leave a concise summary of what already existed, what you added, why it was needed, how to run it,
and what was actually checked. Report missing dependencies and any step that requires the user's
credentials or external authorization. Prefer a small useful harness over a large infrastructure
project.
