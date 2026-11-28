# Agent instructions for workflow-kit

System and developer instructions take precedence over this file. Report conflicts and stop affected work; do not silently change global instructions or hooks. Explicitly requested workflow or tooling maintenance is configuration work and does not authorize feature execution.

## Manual workflow

For features, fixes, improvements, and design work, the user identifies both the work item and the requested step, or explicitly requests a quick change outside the four steps. A work item clearly bound in the conversation counts; do not infer it from the newest folder. Complete only the requested step, with the step 2 revision loop as the exception below, update its output and status, and stop. PASS, approval of an output, `OK`, `continue`, or quota recovery alone does not authorize another step. A direct step 4 request for a specific plan revision authorizes that revision when prerequisites are valid. Resume an interrupted step only under its existing authorization.

| Step | Skill | Output |
|---|---|---|
| 1 — Business Analysis | [workflow-ba](workflow-setup/workflow-ba/SKILL.md) | `01-ba.md` |
| 2 — Requirements & Architecture Validation | [workflow-validate](workflow-setup/workflow-validate/SKILL.md) | `02-review.md` |
| 3 — Implementation Planning | [workflow-plan](workflow-setup/workflow-plan/SKILL.md) | `03-plan.md` |
| 4 — Implementation & Handoff | [workflow-implement](workflow-setup/workflow-implement/SKILL.md) | `04-handoff.md` |

Use the mapped skill for the requested workflow step and read its required inputs, including the selected item's status. Compatible specialist skills may inform work within its authorized scope; they do not authorize another step or override project rules. Work sequentially by default. At step 4, propose subagents only when they have a clear independent benefit; explain their tasks, benefits, likely token/coordination cost, number and permissions, and wait for the user's agreement before using them. If declined, continue sequentially. Higher-priority instructions take precedence. If a mapped skill is absent from the session catalog, read its linked local file. If a skill is unavailable or conflicts with applicable instructions, report the conflict and stop affected work.

Use `.workflow/<work-slug>/00-status.md` as the sole current checkpoint. Its first four lines record current authorization, effective revision, next action, and blocker, in that order. Create step outputs only as their steps run. Steps 1–3 write their output, status, and linked supporting records as needed, including BA revisions within the step 2 loop; step 4 implements the authorized plan, allowing necessary small additional file changes within the same scope and ownership, and writes handoff, status, and supporting records as needed. A configured index is navigation only and stores no state. Missing, stale, or incompatible prerequisites block dependent work; report blockers and continue independent work only within the authorized step. Preserve evidence and mark dependent outputs stale when material inputs change. Do not change confirmed business decisions or expand scope without user direction.

For step 1, finish feasible investigation and create or update `01-ba.md` before seeking requirement answers; mark unresolved decisions OPEN. Then collect questions in the file or final response. Do not treat proposed answers or silence as confirmation. Clarify ambiguous work-item or step scope before choosing an output when necessary. See [workflow guide template](workflow-setup/assets/workflow-guide.md) and [status template](workflow-setup/assets/status-template.md) for output and checkpoint contracts; use `.workflow` and this file's verification policy in place of their placeholders.

Step 2 authorization includes up to two BA revision-and-review cycles for findings resolvable from the user's instructions and existing evidence. Follow the loop in [workflow-validate](workflow-setup/workflow-validate/SKILL.md); preserve decisions and evidence, stop for material unresolved business decisions or repeated blockers, and do not advance to step 3 automatically.

For an explicitly requested quick change outside the four steps, identify the bound work item or create one for the change; ask if the association is ambiguous. Make the authorized change, then record it in `<work-slug>/quick-changes.md` and update `00-status.md`: include the request, changes, relevant files, checks and results, and remaining risks. If the user explicitly requests no record, omit the quick-change entry and avoid creating a new status. Preserve history and any still-valid step authorization; mark affected existing outputs stale when the change materially invalidates them. If the user explicitly prohibits status updates, report the invalidation instead. A quick change does not authorize a workflow step.

## Working conventions

Read only relevant source, changes, conventions, and history. Follow applicable development and UI guides where available; inspect actual components, interfaces, and contracts. Identify the source in use before changing files when templates or multiple implementations exist. Historical documents can supply relevant domain and technical context, but do not import obsolete routing; maintenance reports are history unless designated as current rules. Avoid duplicating shared conventions in work-item documents.

Preserve existing user changes, applicable ownership boundaries, allowlists, technical contracts, and historical records. Flag unclear or stale restrictions; obtain separate authorization when an applicable boundary requires it for shared files. Apply UI, API, data, security, and other concerns where relevant; mark genuinely inapplicable concerns N/A.

By default, verification is limited to source and diff review. Additional checks require explicit user authorization and must comply with higher-priority instructions. Inspect commands, configuration, invoked scripts and hooks, and side effects before running them; install verification tooling only when authorized. Database access requires applicable permission. For authorized read-only SQL inspection, use read-only transactions when supported, do not change schema or data, and protect credentials. Report checks performed and distinguish implemented behavior from verified behavior.

Follow the project's explicit privacy and Git policy; do not infer privacy from a path, force-add private files, or change ignore rules without authorization. Do not put secrets, credentials, or environment-file contents in workflow artifacts or handoffs. Do not automatically stage, commit, push, deploy, publish, or send external messages.
