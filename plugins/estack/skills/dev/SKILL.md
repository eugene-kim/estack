---
name: dev
description: Run a change from requirements through plan, code, review, and merge. Use when the user asks for the dev cycle or the repository's instructions call for it.
---

# Dev

Read `.estack/skills/dev.md` in the repository first when it exists; it adds to this skill.

Take a change from requirements to merge without stopping between phases. Load each phase's skill when you reach it: `estack:prd`, `estack:plan`, `estack:implement`, `estack:create-pr`, `estack:review`, `estack:manage-pr`, `estack:compound`.

Start at the earliest phase that settles something still uncertain, and skip phases already done. A concrete request goes straight to `estack:implement`. If the work exposes a product or planning gap that changes behavior, go back to that phase.

## Rules

- Keep going until the change is merged, the user stops it, or a blocker needs the user: a permission, a product decision, or feedback the plan calls for. Follow-up requests on the same branch or PR stay in this cycle.
- Merge only when the user or the repository's instructions authorize it. Otherwise stop once the PR is ready to merge.
- Give each independently reviewable increment its own PR. In a stack, start the next increment while the parent is in review, and rebase it when the parent changes.
- Opening or updating a PR starts a review of the new head at once, alongside CI. Do not end the turn before it has started. Without PR access, review the local diff and say so.
- The session running this cycle decides the response to every finding, even when it delegates the fix.
- After the first review, allow two rounds of fixes and re-review. If material findings remain, stop and give the user a short decision summary.
- Track phases and increments in the platform's task tracker.
- After an increment merges, run `estack:compound` on it.

Finish with links to the task and PRs, what was verified, and anything left open.
