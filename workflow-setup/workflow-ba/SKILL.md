---
name: workflow-ba
description: Analyze or revise business requirements for a requested step 1, or revise BA within an authorized step 2 review loop. Do not plan or code.
metadata:
  version: "1.1.0"
---

# Step 1 — Business Analysis

Follow applicable project instructions and the workflow guide. Use this skill for this step; paths are project-relative.

## Inputs and authority

Read the user's request, selected feature's 00-status.md if present, and existing 01-ba.md when revising. Read only relevant conventions, domain decisions and code needed to distinguish current behavior from the proposed change. Source code proves current implementation, not desired business policy.

If the feature or requested step is ambiguous, ask only for that missing scope. Once clear, create the feature folder and status if absent; do not create later outputs. Preserve existing files. For a step 2 loop, read the review findings and apply only revisions authorized by the loop in workflow-validate.

## Analysis

- State the problem, objective, current vs desired behavior and exclusions. Propose a reasonable solution and explain meaningful alternatives without turning intake into an endless interview.
- Where the request calls for product or visual design, explore distinct feasible directions, intended user experience and trade-offs; recommend one without inventing preferences or changing confirmed decisions. For straightforward fixes, keep exploration proportional.
- Identify applicable actors, permissions, ownership, preconditions, business rules and states/transitions. For a server-backed system, specify server-enforced permissions. Include validation, main and alternative flows, failure/retry behavior, boundary inputs, related features and measurable acceptance criteria.
- For fixes, distinguish reported symptoms, source-backed observations and any permitted runtime reproduction. For changes, describe compatibility with existing consumers/data.
- Tag facts and decisions CONFIRMED (source/date), PROPOSED (recommendation/rationale) or OPEN (decision needed, options and affected behavior). Never silently settle important permissions, limits, destructive behavior or state transitions. Do not ask requirement questions during investigation or interrupt it with interactive question tools. Finish independent analysis and create/update 01-ba.md before seeking answers; keep dependent decisions OPEN.
- Reuse existing domain vocabulary. Preserve applicable ownership/technical boundaries; flag uncertainty rather than expanding scope. Do not design implementation tasks or write application code.

## Requirement intake after creating the file

After completing feasible analysis and creating/updating 01-ba.md, use one of two approaches: (1) collect all questions in a clear section of that Markdown file and ask the user to fill it in; or (2) list immediate issues and questions in the final response after the file exists, for the user to answer. Prefer numbered lists, short context and minimal tables. Do not assume a proposed answer or silence is confirmation. If no questions remain, do not invent any. This is subject to higher-priority instructions; if the step or feature is ambiguous, clarify that missing scope before selecting an output.

## Output — 01-ba.md

Header: work item, revision, updated time and relevant baseline. Sections:

1. Problem/objective, current vs desired behavior, in/out of scope.
2. Sources and status of evidence; existing constraints still applicable.
3. Actor/permission table; entities and states when relevant.
4. Business rules BR-*, validation, main/alternative/error flows and edge cases.
5. Acceptance AC-* mapped to BR-*; observable conditions, not claims of passed tests.
6. Decisions DEC-* with status/source; unresolved blockers, recommended choices and dependencies. Prefer numbered lists; use tables sparingly.
7. Revision history and handoff pointers for step 2.

Do not copy entire old specs. Keep source pointers and load only required sections. On substantive revision increment revision, preserve decision provenance, and mark dependent review/plan/handoff STALE in status; do not edit old verdicts. A step 2 loop may then review the new revision under its existing authorization.

## Finish

Self-review for unlabelled assumptions, missing actors/negative cases and unverifiable acceptance. Update 00-status.md with decisions, files read, blockers and next action. BA can be complete as a draft with explicit OPEN decisions; it is not validated or approved by that fact. For a standalone step 1, return output location and critical decisions, then stop. In a step 2 loop, return control to the review of the revised BA.
