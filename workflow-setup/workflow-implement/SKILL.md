---
name: workflow-implement
description: Implement an explicitly authorized plan revision for an identified work item at step 4, then hand off. Follow project verification permissions and report actual evidence.
metadata:
  version: "1.0.0"
---

# Step 4 — Implementation & Handoff

Follow applicable project instructions and the workflow guide. Use this skill for this step; paths are project-relative.

## Preconditions

Read 00-status.md, exact approved 03-plan.md revision, its BA/review inputs and existing handoff if resuming. Require an explicit step 4 instruction for this feature; it is authorization for that plan revision, so do not ask again. Missing/stale inputs, NEEDS_REVISION or unresolved material decisions block affected execution. Do not edit BA/review/plan to make the prerequisite appear satisfied.

For a Git project, capture branch/HEAD and staged/unstaged/untracked baseline before edits; otherwise record the relevant workspace baseline. Inspect relevant actual files and drift from plan baseline. Preserve existing changes; if overlapping edits cannot be safely separated, stop affected files. Recheck applicable ownership/shared-file boundaries. Plan inclusion alone does not override a separate integration authorization requirement.

## Execute

- Work tasks in dependency order, re-reading target files before changes. Implement only planned behavior/files. Mechanical details within the agreed contract may be chosen and recorded; business changes, new dependencies or expanded ownership require reporting and stopping the dependent portion.
- Do not refactor unrelated code, mass-format, install tooling, commit/push or stage files. Run migrations or other DB operations only when separately authorized and permitted by project rules. A written schema artifact is not an executed migration.
- If a blocker affects only part of the plan, complete independent authorized tasks and report partial completion precisely. Do not switch steps or invoke a skill to solve it.
- After each meaningful task update status, preserving baseline, tasks completed, pending changes and next action. Resume from evidence and diff, not merely checked boxes; do not replay side effects.

## Verification

- Review changes against the plan, requirements and applicable contracts, distinguishing pre-existing changes.
- Follow the project verification policy and applicable instructions. Inspect commands and side effects before running them; report checks performed, results and limitations. Do not infer permission to run migrations or external operations from a plan alone.
- Fix authorized implementation defects and distinguish implementation from verified behavior.

## Output — 04-handoff.md

Header: work item, handoff revision, exact plan/BA/review revisions, date and baseline. Sections:

Exclude secrets, credentials and environment-file contents from the handoff and supporting evidence.

1. Implementation state: COMPLETED, PARTIAL or BLOCKED; state verification limits.
2. Created/modified files and substantive logic implemented; distinguish existing changes.
3. T-* and AC-* coverage with evidence pointers; distinguish implemented behavior from verified behavior.
4. Review findings and resolutions; exact commands actually run and results, skipped checks and reasons.
5. Unverified behavior, residual risks, missing integrations/data prerequisites and deviations needing a user decision.
6. Remaining verification checklist with prerequisites, steps and expected results for happy/alternative/permission/error cases.
7. Resume/next action if partial, revision history and user decisions needed.

Finish by updating status and reporting the handoff. Do not claim the feature works correctly without appropriate evidence. No automatic commit, push, new step or follow-up task. STOP.
