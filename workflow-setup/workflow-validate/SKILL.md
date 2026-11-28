---
name: workflow-validate
description: Validate BA and architecture for a requested step 2, including a bounded BA revision-and-review loop; do not plan or implement code.
metadata:
  version: "1.1.0"
---

# Step 2 — Requirements & Architecture Validation

Follow applicable project instructions and the workflow guide. Use this skill for this step; paths are project-relative.

## Inputs

Read selected 00-status.md and the requested 01-ba.md revision; read existing review only if revising. Missing BA or ambiguous revision blocks review. Reuse the BA source map and inspect relevant artifacts, conventions, contracts and consumers; apply code, data and architecture checks where relevant. Distinguish documented behavior from live behavior and follow the project verification policy. Do not require a plan/tasks file; they come after this step.

## Review

- Check business consistency, actors/permissions/ownership, state transitions, validations, main/alternative/error flows, edge cases and acceptance coverage.
- Check integration feasibility: existing module responsibilities, routes/DTOs, data constraints, authentication and authorization, compatibility and downstream consumers. Assess transaction/concurrency/idempotency where implicated. Identify cross-owner/shared-file changes and prerequisites.
- Separate confirmed defects, unanswered decisions and unverified assumptions. Each finding needs concrete evidence or a clearly stated evidence gap; do not invent findings to meet a quota. A source location plus trigger and consequence is stronger than a vague best-practice objection.
- Assess proposed product or design directions against the user's goals, feasibility and actual constraints; a different creative direction is not itself a defect. Suggest corrections, including precise replacement wording when useful. Do not silently promote PROPOSED to CONFIRMED.
- Critical/high findings that block safe implementation, unresolved material business decisions or missing essential evidence require NEEDS_REVISION. PASS permits documented nonblocking recommendations only and must state review limits. PASS is not runtime verification or transition authorization.

## Output — 02-review.md

Header: work item, review revision, exact BA input revision, date and relevant baseline including pre-existing changes. Sections:

1. Verdict PASS or NEEDS_REVISION and concise rationale.
2. Scope and evidence map: paths/symbols read, current contracts, missing evidence.
3. Findings F-*: severity, BR/AC/DEC reference, source/location, triggering condition, impact, suggested correction and blocking/nonblocking status.
4. Coverage and architecture impact: requirements vs existing components/contracts; permission/data/compatibility/dependency risks; N/A with reason where applicable.
5. Required decisions/revisions and handoff; verification limits.

## Revision loop and finish

Write the review and status, preserving prior findings and verdicts as linked history when revising. Each verdict applies only to its recorded BA revision and baseline. Mark dependent plan/handoff stale when material findings or BA changes invalidate them.

When NEEDS_REVISION is resolvable from the user's instructions and existing evidence without changing confirmed decisions, step 2 authorization includes revising BA using the mapped step 1 skill and reviewing the new revision. Read that skill using its configured path or host identifier; if it is unavailable or incompatible with this loop, report the conflict and stop affected work. Record the changes and rationale, then reassess affected findings and their consequences for the whole BA. Preserve prior verdicts; never relabel an old verdict as PASS. Repeat at most twice per step 2 request, including any resumption, and record the cycle count in status. If the same blocker persists, evidence is insufficient, a material business decision is needed, or the limit is reached, stop with NEEDS_REVISION, state the remaining blocker and ask for the necessary decision or next instruction. Continue independent review where useful; never invent confirmation. After user input, resume only under the existing scope and remaining cycle limit. If PASS, report the BA revision and await an explicit step 3 command. Do not implement code or advance automatically.
