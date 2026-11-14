---
name: workflow-plan
description: Produce a technical implementation plan only when the user requests step 3 for an identified feature with a current PASS review. Do not implement code or invoke execution skills.
metadata:
  version: "1.0.0"
---

# Step 3 — Implementation Planning

Follow applicable project instructions and the workflow guide. Use this skill for this step; paths are project-relative.

## Inputs and prerequisites

Read 00-status.md, current 01-ba.md, 02-review.md and existing plan when revising. Require PASS tied to the current BA, no unresolved material decisions, and the user's step 3 instruction. Inspect only relevant source/diffs since the reviewed baseline; HEAD alone does not describe uncommitted changes. If drift materially invalidates review, report and stop affected planning rather than rerun step 2 or patch BA.

## Technical design

- Reuse applicable architecture and conventions; inspect the relevant existing artifacts, interfaces, boundaries and consumers before proposing names or files. When multiple copies or templates exist, identify the source actually used before selecting target files.
- Define exact target files (create/modify), responsibilities and UI component tree where relevant; check new paths are unused. Identify integration changes with their owner, prerequisites and authorization status.
- Specify relevant frontend/backend changes, API method/path/request/response/error contract, data/schema changes, authentication vs authorization, business rules, validation, error mapping and compatibility. For transaction/concurrency/idempotency specify the actual strategy and affected operations, or state N/A with reason.
- Identify authorization and operational prerequisites for migrations, DB queries or provisioning. Identify manual/external prerequisites rather than hiding them as automatic tasks.
- Break into ordered tasks T-* with dependencies, exact files, inputs/outputs/interfaces, BR/AC coverage, implementation guidance, verification criteria and checkpoint. Avoid full implementation bodies. Do not use vague tasks such as 'handle errors' without conditions/expected behavior.
- Distinguish mechanical implementation choices from business decisions. Important missing behavior is a blocker; don't make it up. Keep plan proportional and in one file, without ticket files, tracker publication or execution engines.
- Plan verification permitted by the project policy and applicable instructions; inspect commands and side effects before proposing them. Record checks requiring additional authorization.

## Output — 03-plan.md

Header: work item, plan revision, BA/review input revisions, date and relevant baseline. Sections:

1. Goal, scope/exclusions, confirmed constraints and design decisions.
2. File map, component/module responsibilities and contracts.
3. Applicable data/auth/validation/errors/transaction/concurrency/idempotency/compatibility details.
4. Ordered tasks, dependencies and checkpoints; coverage matrix AC-* → T-*.
5. Permitted verification, exact commands where known, and checks requiring authorization.
6. Blockers/integration prerequisites, remaining verification guidance and risks.
7. Revision history and execution handoff with explicit input revision.

## Finish

Self-review coverage, dependency order, naming/interface consistency and unresolved choices. Write plan, status and linked supporting evidence when needed. Mark prior handoff stale when changed plan invalidates it. Report ready or blocked; await an explicit step 4 command. A plan file is not permission to execute it. STOP.
