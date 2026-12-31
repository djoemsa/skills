---
name: new-loop
description: Create a recurring workstream with a clear charter, file-based state, and a useful way to resume future runs. Use when the user wants an ongoing domain, recurring investigation, or agent-owned workstream; skip for one-off tasks.
---

# Create a recurring workstream

A loop is a recurring workstream with an outcome, inputs, cadence, and durable state. It may be
manual or driven by an external schedule. Creating the files does not create or authorize a
scheduler, connector, credential, or production action.

## Gather the charter

Infer what the user has already specified and ask only for missing details that change the design:

1. Short name and desired outcome.
2. Trigger or cadence. Use `manual` when no schedule was requested.
3. Inputs, tools, and data sources.
4. Expected outputs and where they belong.
5. Safety limits, approval points, and what the loop should do when it finds nothing actionable.

Do not put secrets in the charter. Refer to an approved local secret store or existing connector.

## Bootstrap or extend the knowledge base

Inspect the intended knowledge-base root before creating files. If the user has not chosen a
location, use the current repository only when the workstream belongs there; otherwise ask for a
location if that choice materially affects sharing or persistence.

Use or create a small structure only as needed, for example:

```text
ARCHITECTURE.md
LOG.md
signals/
docs/
domains/<name>/README.md
```

Use a short root `AGENTS.md` section as a map to the knowledge base when future Codex sessions
should discover it. Keep architecture, domain state, and chronological events in their own files.
Check for existing equivalents and collisions before writing. Extend existing artifacts without
overwriting unrelated content.

## Prove the workflow safely

Describe the first run and verify that its instructions are usable. Use a small, reversible sample
or read-only input when possible. Do not send messages, change production data, publish content,
deploy, or incur external costs unless the user explicitly authorized that action.

If the first useful run requires a missing tool, credential, schedule, or approval, leave the
workstream ready to resume and record the blocker. Do not invent a successful run.

## Keep state useful

Start with a short `domains/<name>/README.md` containing the goal, cadence, inputs, outputs,
current focus, backlog, and a dated timeline. Append to `LOG.md` only for a meaningful milestone
or result. Update current state when the work changes; do not turn the log into a duplicate copy
of the README.

For code-shipping loops, use the repository's normal branch, test, review, and release process.
Every run should leave a clear next action and links to the evidence it produced.

## Report back

Summarize the charter, created or reused paths, the safe validation performed, how to run it again,
and any missing capability or authorization.
