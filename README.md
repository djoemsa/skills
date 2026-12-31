# Joe's Codex Skills

A portable set of Codex instructions and skills for my personal workflow across projects and devices.

## Sources and credit

This pack is informed by the public [AI Builder Club skills repository](https://github.com/AI-Builder-Club/skills), created by Jason Zhou (AI Jason) and shared by AI Builder Club. Its codebase harness and loop engineering ideas were useful sources and inspiration. The upstream project remains the canonical source for its own material and history.

This repository is an independent adaptation for my conventions. It selects and rewrites ideas for Codex, separate CLI sessions, Windows-first operation, file-based planning and review, and a monitored planner/implementer/reviewer workflow. The orchestration policy, role assignments, and screenshot process reflect my own preferences. This is not an official AI Builder Club release, and the contents may differ from the upstream repository.

## Contents

- [`AGENTS.md`](AGENTS.md) — short global defaults for Codex.
- [`.agents/skills/`](.agents/skills/) — six portable Codex skills:
  - `codex-orchestration` — isolated CLI sessions and persistent orchestration.
  - `setup-codebase-harness` — make a project easier for agents to understand and verify.
  - `new-loop` — establish a repeatable, file-based work loop.
  - `agent-context-audit` — inspect and improve agent instructions.
  - `git-workflow` — branches, atomic commits, local integration, and authorized pushes.
  - `e2e-screenshots` — ordered browser evidence and screenshot records.

## Install

Copy `AGENTS.md` into the global Codex instructions file for your installation, and copy the skill folders under `.agents/skills/` into the user-level skills directory recognized by Codex. On Windows, that is typically `%USERPROFILE%\.agents\skills`; check the active Codex installation if it uses a custom `CODEX_HOME`. Preserve any existing instructions and skills when installing.

Keep project-specific commands and facts in each project's own `AGENTS.md`. Review model availability and CLI options on each device before starting a worker; this pack does not include credentials or guarantee access to a model.
