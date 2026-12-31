---
name: e2e-screenshots
description: Run or document browser end-to-end verification with a complete, ordered screenshot record. Use when the user asks for E2E evidence, screenshot documentation, or a visual repro/retest; use a fresh isolated CLI executor, not a Codex subagent.
---

# E2E screenshot evidence

Capture evidence that lets a reviewer follow the requested user flow and verify the result. Run
Luna at high effort in a fresh Codex CLI process monitored by the orchestrator, separate from the
orchestrator and implementation contexts. Resolve Luna's exact model selector or CLI-supported
profile from the active installation; do not guess an ID or silently substitute another model or
provider. Use `--no-subagents` and `--no-read-memories` when supported. If Luna cannot be launched
in a separate CLI process, report the executor stage as blocked instead of using a Codex subagent.

## Choose the run location and name

Follow the repository's screenshot convention when it has one. Otherwise, use an ignored local
folder such as `.local/screenshots/<run-name>/`. Keep evidence out of tracked source unless the
user asks to publish it.

Create one folder per run. Use kebab-case and describe the feature and purpose. Include an issue
number first when relevant. Add `-repro`, `-retest`, or `-verify` when it clarifies the run.

## Execute the flow in a fresh session

Before starting, confirm the available CLI, Luna selector/profile, browser driver, app URL, test
account, and environment. Give the executor a self-contained task brief with the required flow,
target URL, expected behavior, data constraints, screenshot path, and report format. Do not pass
conversation history or another worker's conclusions.

Follow the real user flow step by step. Capture every distinct relevant state, including form
input, modal open/fill/submit/close, changed totals or selections, success or error feedback, and
the decisive outcome. Include blocked or negative cases when they are part of the acceptance
criteria. Do not skip a visible transition just to reduce the screenshot count.

Use full-page, uncropped PNGs by default so the URL, surrounding page, and relevant state remain
visible. Use another format or capture mode only when the browser cannot show the evidence clearly;
explain the limitation. Do not capture passwords, access tokens, or unnecessary personal data.

Name screenshots in flow order, for example `step-01-login.png`, `step-02-login-filled.png`, and
`step-03-dashboard.png`. Keep the names descriptive enough to understand the sequence without
opening every image.

## Write the run README

Every run folder gets a concise `README.md` containing:

1. **Title:** feature or issue and what the run checked.
2. **Context:** branch, commit, URL/environment, relevant tenant or account role, and browser.
   Redact identifying or sensitive details where they are not needed.
3. **Verdict:** whether the evidence confirms the expected behavior or shows a defect.
4. **Key evidence:** the tested data or state transitions. For data-mapping bugs, record the
   relevant layers, such as selected value → request → stored value → list → detail.
5. **Screenshot index:** one line per image, in step order, with what it shows.
6. **Notes:** substitutions, seeded data, forced states, missing captures, or other limitations.

The executor reports its actual model, session, commands, exit status, screenshot paths, and
limitations. The orchestrator checks that the files exist and match the report; a narrative alone
is not proof.

## Keep publication separate

Keep screenshots local by default. If the user authorizes a push, follow `git-workflow` and publish
only the approved artifacts and branch. A push does not authorize opening a pull request, posting a
comment, or embedding images in external content.
