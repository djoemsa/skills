---
name: setup-workflow
description: Set up an opt-in, project-scoped Codex workflow by selecting and installing only relevant skills and adding concise project instructions. Use when the user asks to prepare a repository for this skills pack.
---

# Set up a project workflow

Use this skill only when the user asks to set up or adapt a project's workflow. The pack is a
library of optional capabilities. Do not enable orchestration or install every skill by default.

## Inspect and select

1. Inspect the project root, its `AGENTS.md` files, `.agents/skills/` and Git status. Preserve
   existing instructions, skills and user changes. The target project does not need to be a Git
   repository or already contain `AGENTS.md` or `.agents/`; create the needed project files and
   directories when absent. Do not initialize Git as a side effect.
2. Read the task request and choose only the skills that support the requested project workflow.
   Ask a concise question only if an unresolved choice would change whether workers are launched
   or files are installed.
3. Keep orchestration disabled unless the user explicitly asks for isolated planner, implementer
   and reviewer sessions. A landing page or other ordinary task does not enable orchestration by
   itself.

| Skill | Install when |
| --- | --- |
| `codex-orchestration` | The user explicitly wants the context-isolated multi-stage worker workflow. |
| `setup-codebase-harness` | The project needs a repeatable agent-ready run and verification setup. |
| `new-loop` | The user wants recurring or resumable work with durable project state. |
| `agent-context-audit` | The project needs its agent instructions reviewed or improved. |
| `git-workflow` | The project should adopt this pack's branch, commit, integration and push conventions. |
| `e2e-screenshots` | Browser E2E or visual evidence is part of the requested project workflow. |

## Find the source and install selected skills

Get every project skill from a local checkout of `djoemsa/skills`. Never use sibling folders in
the global user skills directory as a source; they may belong to unrelated packs.

Resolve the checkout in this order: a local `source-path.txt` beside this installed `SKILL.md`,
a path supplied by the user, the `DJOEMSA_SKILLS_REPO` environment variable, then a
`djoemsa/skills` checkout already identified in the current workspace. The local pointer file
contains only the path to the source checkout and is device configuration, not project content.
Verify the checkout's Git remote identifies `https://github.com/djoemsa/skills` before copying.
If no checkout can be found or verified, stop and ask for its path. Do not clone, fetch, or
substitute another source without the user's authorization.

Copy only selected complete skill folders into the project's `.agents/skills/<skill-name>/`.
Keep existing destinations by default. On an explicit upgrade request, compare only the
requested installed skills with the verified checkout's committed main branch. Skip identical
copies. Replace an older skill only if its complete file inventory and contents match a prior
version in that repository's main history. Protect staged and unstaged changes to tracked
files. For wholly untracked or non-Git installs, an exact historical match suffices.
Read replacement files from the same committed main revision used for comparison.
Preserve customized, unknown or linked destinations and report conflicts. Never replace run
state, project instructions or unrelated skills during an upgrade. Keep all workflow skills
project-local. Never install another pack skill globally.

## Record the project's choice

Create or carefully update the nearest applicable project `AGENTS.md`. Preserve unrelated content
and add a short section that lists the selected project-local skills and when to use them. State
plainly that direct work is the default. Only add an orchestration enablement rule when the user
explicitly chose orchestration. Do not copy the global role/model table into project instructions
unless the user asks; the orchestration skill owns those details.

When enabling orchestration or upgrading an already enabled orchestration skill, add this
startup rule once if absent. Preserve existing instructions and respect conflicting rules.
Skip instruction changes for conflicted upgrades.

> On a continuation or account switch, use the project codex-orchestration skill to discover
> the matching run under .orchestration/runs/ and verify its checkpoint before starting work.
> Assigned workers follow their brief and skip run discovery.

Add local runtime folders such as `.orchestration/` or `.local/screenshots/` to Git's local
exclude file or the project's existing ignore rules, following its conventions. Do not add
generated reports, screenshots, credentials, worker logs or local state to version control unless
the user asks.

## Verify and report

Check that only selected skill folders and the intended instructions changed. Check the project's
Git status and confirm runtime artifacts are ignored when relevant. Do not run project tests just
to validate installation. Report the selected skills, instruction file, source used, and any
existing conflicts or items left for the user.
