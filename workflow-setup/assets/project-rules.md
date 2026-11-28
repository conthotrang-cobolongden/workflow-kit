# Project workflow block template

Adapt the content below; remove this heading and all `{{...}}` placeholders. Keep the markers for safe later updates. Skill paths should be project-relative when possible; when a host identifier is used, record it accurately and do not claim it is a file path.

<!-- workflow-kit:start -->
## Manual four-step workflow

For feature work, fixes, improvements, or design work, the user identifies both the work item and the requested step, or explicitly requests a quick change outside the four steps. A clearly bound item in the conversation counts; do not infer it from recency. Complete the requested step, including the step 2 revision loop described in the guide, and stop; a PASS, approval, `OK`, `continue`, or quota recovery does not by itself authorize a different step. Resume an interrupted step only under its existing authorization. A direct request for step 4 and a specific plan revision authorizes that revision if prerequisites are valid.

| Step | Selected skill (name and exact path or host ID) | Output |
|---|---|---|
| 1 — Business Analysis | {{STEP_1_SKILL}} | `01-ba.md` |
| 2 — Requirements & Architecture Validation | {{STEP_2_SKILL}} | `02-review.md` |
| 3 — Implementation Planning | {{STEP_3_SKILL}} | `03-plan.md` |
| 4 — Implementation & Handoff | {{STEP_4_SKILL}} | `04-handoff.md` |

Use the mapped skill for the requested step and read its required inputs, this project's workflow guide and the selected item's status. Compatible specialist skills may inform the authorized work, without starting another step or overriding project rules. Work sequentially by default. At step 4, propose subagents only for a clear independent benefit: state their tasks, benefits, likely token and coordination cost, number and permissions; wait for the user's agreement before using them. If declined, continue sequentially. Higher-priority instructions take precedence. If the mapped skill is absent from the session catalog but its local file is accessible, read it directly. If a skill is unavailable or conflicts with applicable instructions, report the conflict and stop affected work.

Use `{{WORK_ROOT}}/<work-slug>/00-status.md` as the sole current checkpoint. Its first four lines are current authorization, effective revision, next action, and blocker, in that order. Long history or evidence may reside in linked supporting files; keep the actionable current summary in status. An optional index may group items and link to their status files, but stores no state; read status for current information. Create step outputs only as their steps run. Steps 1–3 write their own output, status, and linked supporting records as needed, including BA revisions during the step 2 loop. Step 4 implements the authorized plan, allowing necessary small additional file changes within the same scope and ownership, and writes handoff, status, and linked supporting records as needed. Update a configured index only for navigation. Missing, stale, or incompatible prerequisites block dependent work; do not silently perform another step. Report blockers and continue independent work only within the authorized step. Preserve prior evidence and mark dependent outputs stale when a material input changes. Do not change confirmed business decisions or expand scope without user direction.

Step 2 authorization includes the bounded BA revision-and-review loop in `{{GUIDE_PATH}}`; it does not authorize step 3. For an explicitly requested quick change outside the four steps, identify the bound work item or create one; ask when its association is ambiguous. Make the authorized change, append the request, changes, relevant files, checks/results and remaining risks to `quick-changes.md` in the work-item folder, and update status. If the user explicitly requests no record, omit the entry and avoid creating a new status. Preserve history and still-valid authorization, mark affected existing outputs stale when materially invalidated, and do not start a workflow step. If the user explicitly prohibits status updates, report the invalidation instead.

Read only relevant source, changed files, conventions, and history. Use the project's development guide and, for UI work, its UI guide and actual component props and contracts where available; avoid duplicating shared conventions in work-item documents. When projects contain templates or multiple implementations, identify the source in use before choosing files to change. Historical documents may supply applicable domain and technical context; do not adopt obsolete workflow routing from them. Treat maintenance reports as history unless the project designates them as current rules.

Preserve existing user changes, applicable ownership boundaries, allowlists, and technical contracts. Flag unclear or stale restrictions; where a boundary requires separate integration authorization for shared files, obtain it before changing those files. Apply UI, API, data, security, and other concerns when relevant to the work; mark genuinely inapplicable concerns N/A.

Verification permissions: {{VERIFICATION_POLICY}}. Inspect applicable commands, configuration, invoked hooks and scripts, and side effects before running them. Install tooling for verification only with explicit authorization. Database access requires the project's applicable permission; where read-only SQL inspection is authorized, use read-only transactions if supported, do not modify schema or data, and protect credentials and environment contents. Report what was checked and distinguish implementation from verified behavior.

Follow the project's explicit privacy and Git policy for workflow artifacts and existing team documents; do not infer privacy from a path, force-add private files, or change ignore rules without authorization. Keep historical records and do not expose secrets, credentials, or `.env` contents in workflow artifacts or handoffs.

Do not automatically stage, commit, push, deploy, publish, or send external messages; do not silently change global instructions or hooks. Setup or changes to workflow configuration do not authorize feature work. See `{{GUIDE_PATH}}` for input, output, and status contracts.
<!-- workflow-kit:end -->
