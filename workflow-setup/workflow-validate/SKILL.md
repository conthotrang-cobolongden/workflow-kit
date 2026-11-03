---
name: workflow-validate
description: Validate BA and architecture against the existing project only when the user requests step 2 for an identified feature. Return PASS or NEEDS_REVISION without editing BA or code.
metadata:
  version: "1.0.0"
---

# Step 2 — Requirements & Architecture Validation

Follow applicable project instructions and the workflow guide. Use this skill for this step; paths are project-relative.

## Inputs

Read selected 00-status.md and the requested 01-ba.md revision; read existing review only if revising. Missing BA or ambiguous revision blocks review; do not write BA yourself. Reuse the BA source map and inspect relevant artifacts, conventions, contracts and consumers; apply code, data and architecture checks where relevant. Distinguish documented behavior from live behavior and follow the project verification policy. Do not require a plan/tasks file; they come after this step.

## Review

- Check business consistency, actors/permissions/ownership, state transitions, validations, main/alternative/error flows, edge cases and acceptance coverage.
- Check integration feasibility: existing module responsibilities, routes/DTOs, data constraints, authentication and authorization, compatibility and downstream consumers. Assess transaction/concurrency/idempotency where implicated. Identify cross-owner/shared-file changes and prerequisites.
- Separate confirmed defects, unanswered decisions and unverified assumptions. Each finding needs concrete evidence or a clearly stated evidence gap; do not invent findings to meet a quota. A source location plus trigger and consequence is stronger than a vague best-practice objection.
- Suggest corrections, including precise replacement wording when useful, but do not apply edits to BA or code. Do not silently promote PROPOSED to CONFIRMED.
- Critical/high findings that block safe implementation, unresolved material business decisions or missing essential evidence require NEEDS_REVISION. PASS permits documented nonblocking recommendations only and must state review limits. PASS is not runtime verification or transition authorization.

## Output — 02-review.md

Header: work item, review revision, exact BA input revision, date and relevant baseline including pre-existing changes. Sections:

1. Verdict PASS or NEEDS_REVISION and concise rationale.
2. Scope and evidence map: paths/symbols read, current contracts, missing evidence.
3. Findings F-*: severity, BR/AC/DEC reference, source/location, triggering condition, impact, suggested correction and blocking/nonblocking status.
4. Coverage and architecture impact: requirements vs existing components/contracts; permission/data/compatibility/dependency risks; N/A with reason where applicable.
5. Required decisions/revisions and handoff; verification limits.

## Finish

Write review, status and linked supporting evidence when needed. A new verdict applies only to its recorded BA revision/baseline. Update status and mark dependent plan/handoff stale if material findings invalidate them. If NEEDS_REVISION, identify the step the user should request; do not execute it. If PASS, await an explicit step 3 command. STOP.
