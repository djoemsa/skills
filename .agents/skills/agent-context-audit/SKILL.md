---
name: agent-context-audit
description: Audit a repository's instructions, skills, and agent-facing docs for conflicts, stale facts, duplication, excess always-loaded context, and missing operational knowledge. Use when the user asks for a context or AGENTS.md audit; report findings before editing unless the user also asked for fixes.
---

# Audit agent context

Audit the repository's agent-facing context against the code and tools that exist today. Keep the
audit vendor-neutral: include the files and features used by the active client, such as `AGENTS.md`,
`.agents/skills/**/SKILL.md`, project docs, agent definitions, hooks, and tool schemas.

## Inventory and verify

1. Find root and nested agent instruction files and the skills or references they point to.
2. Identify which files load every session and which load only for a matching task.
3. Verify concrete claims about commands, paths, scripts, services, and configuration against the
   repository. Do not label something stale based only on age or style.
4. Check docs against actual code, tests, CI, and scripts for important facts agents would
   otherwise have to guess.

## Evaluate the context

Look for:

- Conflicting directions across instruction layers.
- Hard rules that encode a preference instead of a real constraint.
- Long task-specific procedures that belong in an on-demand skill or reference.
- Repeated instructions that can drift out of sync.
- Stale facts, unsupported commands, and missing links to the source of truth.
- Important operational knowledge that is visible in the repository but absent from agent docs.
- Checklists or examples that constrain work without improving correctness.

Keep hard constraints where mistakes have real security, data, billing, or irreversible impact.
Prefer concrete project facts and clear routing over restating ordinary coding advice.

## Report and edit

For an audit-only request, return a concise scorecard and prioritized findings. Include file and
line, observed evidence, why it matters, severity, and a concrete proposed change. Keep the highest
value findings first; do not pad the report with wording preferences.

When the user asked for fixes, apply the supported changes with a narrow diff. When they asked
only for an audit, wait for their choice before editing. After edits, inspect the diff and verify
the changed claims against their sources. Do not run checks that the active instructions or user
did not authorize.
