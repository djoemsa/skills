# djoemsa's Codex Skills

A portable set of Codex instructions and skills for my personal workflow across projects and devices.

## Sources and credit

This pack is informed by the public [AI Builder Club skills repository](https://github.com/AI-Builder-Club/skills), created by Jason Zhou (AI Jason) and shared by AI Builder Club. Its codebase harness and loop engineering ideas were useful sources and inspiration. The upstream project remains the canonical source for its own material and history.

This repository is an independent adaptation for my conventions. It selects and rewrites ideas for Codex, separate CLI sessions, Windows-first operation, file-based planning and review, and a monitored planner/implementer/reviewer workflow. The orchestration policy, role assignments, and screenshot process reflect my own preferences. This is not an official AI Builder Club release, and the contents may differ from the upstream repository.

## Contents

- [`AGENTS.md`](AGENTS.md) — neutral personal defaults. It keeps small tasks direct and does not
  enable orchestration automatically.
- [`.agents/skills/`](.agents/skills/) — seven portable Codex skills:
  - `setup-workflow` — opt in to a project setup and copy only selected skills into project scope.
  - `codex-orchestration` — isolated CLI sessions, project-local account-switch checkpoints, and
    persistent orchestration.
  - `setup-codebase-harness` — make a project easier for agents to understand and verify.
  - `new-loop` — establish a repeatable, file-based work loop.
  - `agent-context-audit` — inspect and improve agent instructions.
  - `git-workflow` — branches, atomic commits, local integration, and authorized pushes.
  - `e2e-screenshots` — ordered browser evidence and screenshot records.

## Use this pack

Choose either install approach:

1. **Keep the whole repository as your source bundle.** Download or clone this repository to the
   device. When a project needs skills, use `setup-workflow` to copy only the selected ones into
   that project's `.agents/skills/`. The rest stay in this checkout.
2. **Install only `setup-workflow` globally.** Copy just
   `.agents/skills/setup-workflow/` into the user-level Codex skills directory. Keep a checkout of
   this repository available as its source; it still needs the repo to copy skills from. When you
   invoke it for a project, it installs only the selected skills into that project. No other pack
   skills are installed globally.

On Windows, the user skills directory is typically `%USERPROFILE%\.agents\skills`; check the
active Codex installation if it uses a custom `CODEX_HOME`. Point `setup-workflow` to the source
checkout with `DJOEMSA_SKILLS_REPO`, provide the path when asked, or store it in `source-path.txt`
beside the installed `setup-workflow/SKILL.md`. Keep that machine-specific pointer out of this
repository.

Ask Codex to set up a workflow in a project when you want project-local skills. The setup skill
preserves existing files, installs only selected skills under that project's `.agents/skills/`,
and records the choice in project instructions. Orchestration stays off unless you explicitly
choose it. A landing page can use its relevant project skills without inheriting this worker
workflow.

## Resume an orchestrated project

In an existing project, ask `$setup-workflow upgrade codex-orchestration in this project`.
The installer preserves customized copies and reports conflicts. New installations include
recovery automatically. Keep the global installer and source checkout current.

After switching accounts, open the same primary checkout and say
`Resume the orchestrated task <task-id> from its checkpoint.`
The orchestrator checks the run under `.orchestration/runs/` before starting workers.
A fresh planner verifies detailed evidence when the old session is unavailable.
Checkpoints are local and ignored by Git. A separate clone needs its own copy of the run files.

Keep project-specific commands and facts in that project's own `AGENTS.md`. Review model
availability and CLI options on each device before starting workers; this pack does not include
credentials or guarantee access to a model.
