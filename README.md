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
  - `codex-orchestration` — isolated CLI sessions and persistent orchestration.
  - `setup-codebase-harness` — make a project easier for agents to understand and verify.
  - `new-loop` — establish a repeatable, file-based work loop.
  - `agent-context-audit` — inspect and improve agent instructions.
  - `git-workflow` — branches, atomic commits, local integration, and authorized pushes.
  - `e2e-screenshots` — ordered browser evidence and screenshot records.

## Use this pack

Keep this repository as the source bundle. Install `setup-workflow` in the user-level Codex skills
directory and keep a checkout of this repository available on the device. On Windows, the user
skills directory is typically `%USERPROFILE%\.agents\skills`; check the active Codex installation
if it uses a custom `CODEX_HOME`. The other skills can remain in this repository until a project
setup selects and copies them. Set `DJOEMSA_SKILLS_REPO` to the checkout path, or provide that path
when asked, so `setup-workflow` always copies from this repository. A device can instead store the
checkout path in `source-path.txt` beside its installed `setup-workflow/SKILL.md`; keep that
machine-specific file local and out of this repository.

Ask Codex to set up a workflow in a project when you want project-local skills. The setup skill
preserves existing files, installs only selected skills under that project's `.agents/skills/`,
and records the choice in project instructions. Orchestration stays off unless you explicitly
choose it. A landing page can use its relevant project skills without inheriting this worker
workflow.

Keep project-specific commands and facts in that project's own `AGENTS.md`. Review model
availability and CLI options on each device before starting workers; this pack does not include
credentials or guarantee access to a model.
