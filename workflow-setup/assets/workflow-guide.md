# Manual four-step workflow

Configure this guide for the project. Remove this instruction and replace the placeholders `{{WORK_ROOT}}` and `{{VERIFICATION_POLICY}}`.

## Commands

- `Run step 1 for <work item>: <request>` — analyze, then stop.
- `Run step 2 for <work item>, reviewing analysis revision <n>` — validate that revision, then stop.
- `Run step 3 for <work item>, based on the current PASS review` — plan, then stop.
- `Run step 4 for <work item> using plan revision <n>` — execute the authorized plan, hand off, then stop.
- `Resume step <n> for <work item> from its status` — resume the same authorized step; reconcile the recorded state with actual files.

Each work item lives in `{{WORK_ROOT}}/<work-slug>/`. Create `00-status.md` at the start of the first requested step. Create the other files only as their respective steps are performed:

| Step | File | Purpose and prerequisite |
|---|---|---|
| 1 | `01-analysis.md` | Problem, scope, relevant stakeholders, decisions, acceptance criteria and open questions. |
| 2 | `02-review.md` | Evidence, findings, limitations and PASS or NEEDS_REVISION for the exact analysis revision; analysis must exist. |
| 3 | `03-plan.md` | Design, ordered tasks, affected artifacts, dependencies and verification; requires a current PASS and resolved material decisions. |
| 4 | `04-handoff.md` | Actual changes, completed/blocked tasks, evidence, verification limits and remaining actions; requires explicit authorization for a current plan revision. |

Each output records its revision, relevant input revisions and baseline. A material input change makes dependent outputs stale; retain the old evidence and wait for a user-requested step. A PASS does not itself start planning. A plan does not itself authorize execution. Do not silently settle decisions that materially change the user's intent.

Status is the sole current checkpoint. Its first four lines record current authorization, effective revision, next action, and blocker, in that order. Use the project's status template, record work actually performed, and preserve existing changes. Long history or evidence may be moved to linked files; keep the current actionable summary in status and preserve the linked records. Supporting files do not become checkpoints.

An optional minimal index may group work items and link to each item's status. It is a navigation aid only: do not record or duplicate state, authorization, revisions, next actions, blockers, or verdicts in it. Read the linked status for current information. Create or update the index when requested or configured for the project; preserve existing entries and groups.

Scope and verification depend on the deliverable and applicable project rules; use N/A where a topic does not apply. Verification policy for this project: {{VERIFICATION_POLICY}}. Report actual checks and avoid claiming behavior that was not verified.
