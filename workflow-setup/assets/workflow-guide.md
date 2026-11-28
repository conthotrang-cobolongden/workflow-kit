# Manual four-step workflow

Configure this guide for the project. Remove this instruction and replace the placeholders `{{WORK_ROOT}}` and `{{VERIFICATION_POLICY}}`.

## Commands

- `Run step 1 for <work item>: <request>` — analyze, then stop.
- `Run step 2 for <work item>, reviewing analysis revision <n>` — validate, automatically revise and re-review resolvable findings within the loop below, then stop.
- `Run step 3 for <work item>, based on the current PASS review` — plan, then stop.
- `Run step 4 for <work item> using plan revision <n>` — execute the authorized plan, hand off, then stop.
- `Resume step <n> for <work item> from its status` — resume the same authorized step; reconcile the recorded state with actual files.
- `Make <small change> for <work item> without the four-step workflow` — make the authorized change and record it as a quick change below.

Each work item lives in `{{WORK_ROOT}}/<work-slug>/`. Create `00-status.md` at the start of the first requested step. Create the following step output files only as their respective steps are performed:

| Step | File | Purpose and prerequisite |
|---|---|---|
| 1 | `01-ba.md` | Problem, scope, relevant stakeholders, decisions, acceptance criteria and open questions. |
| 2 | `02-review.md` | Evidence, findings, limitations and PASS or NEEDS_REVISION for the exact analysis revision; analysis must exist. |
| 3 | `03-plan.md` | Design, ordered tasks, affected artifacts, dependencies and verification; requires a current PASS and resolved material decisions. |
| 4 | `04-handoff.md` | Actual changes, completed/blocked tasks, evidence, verification limits and remaining actions; requires explicit authorization for a current plan revision. |

Each output records its revision, relevant input revisions and baseline. A material input change makes dependent outputs stale; retain the old evidence and wait for a user-requested step. A PASS does not itself start planning. A plan does not itself authorize execution. Do not silently settle decisions that materially change the user's intent.

## Review loop

Step 2 may revise BA and review it again when findings can be resolved using the user's instructions and existing evidence, without changing confirmed decisions. Preserve each prior verdict and evidence, increment the BA revision, reassess affected findings and consequences, and record the current cycle count in status. Run at most two revision-and-review cycles per step 2 request, including resumption. Stop with NEEDS_REVISION if a material decision or evidence is missing, a blocker persists, or the limit is reached; ask for the necessary decision or next instruction. PASS applies only to the reviewed BA revision and does not authorize step 3.

## Quick changes

An explicit request to skip the four-step workflow for a change authorizes the change and a concise record, not a workflow step. Reuse the work item bound in the conversation; create one if the change is separate, and ask if the association is ambiguous. Append a dated entry to `<work-slug>/quick-changes.md` with the request, change, relevant files, checks and results, and remaining risks. Create or update status using the four-line checkpoint contract, preserve still-valid authorization and history, and mark affected existing outputs stale only if the change materially invalidates them. If the user explicitly requests no record, omit the entry and avoid creating a new status; still flag material invalidation in existing status. If the user explicitly prohibits status updates, report the invalidation instead. Follow privacy and verification policies.

## Handoff and delegation

The step 3 plan includes a start-here section for a new agent: goal and user intent, decisions and rationale, relevant BA/review and source pointers, input revisions and baseline, scope, tasks, acceptance, verification permissions, prerequisites and open issues. The new agent rechecks actual source, workspace and available tools; the record cannot provide unavailable chat, access or credentials. Step 4 runs sequentially by default. When a subagent offers a clear independent benefit, propose the bounded task, benefit, likely token/coordination cost, number and permissions, and obtain the user's agreement before dispatch. If declined, continue sequentially; higher-priority instructions take precedence. The primary agent remains accountable for integration and review.

## Status and verification

Status is the sole current checkpoint. Its first four lines record current authorization, effective revision, next action, and blocker, in that order. Use the project's status template, record work actually performed, and preserve existing changes. Long history or evidence may be moved to linked files; keep the current actionable summary in status and preserve the linked records. Supporting files do not become checkpoints.

An optional minimal index may group work items and link to each item's status. It is a navigation aid only: do not record or duplicate state, authorization, revisions, next actions, blockers, or verdicts in it. Read the linked status for current information. Create or update the index when requested or configured for the project; preserve existing entries and groups.

Scope and verification depend on the deliverable and applicable project rules; use N/A where a topic does not apply. Verification policy for this project: {{VERIFICATION_POLICY}}. Report actual checks and avoid claiming behavior that was not verified.
