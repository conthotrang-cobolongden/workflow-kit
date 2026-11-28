---
name: workflow-setup
description: Configure a reusable four-step workflow with quick-change records and a bounded review loop; use when installing or updating project workflow configuration, not for executing feature work.
---

# Set up a four-step workflow

Configure the user's project, then stop. Setup is configuration work and never authorizes feature execution, external publication, installation of dependencies, or an automatic transition into step 1. Respect higher-priority instructions and existing user-authorized project constraints.

## Gather and inspect

1. Identify the target project. Unless the user selects alternatives, use these defaults, with paths relative to the target project:

   | Step | Default skill | Output |
   |---|---|---|
   | 1 — Business Analysis | `workflow-ba` at `.agents/skills/workflow-ba/SKILL.md` | `01-ba.md` |
   | 2 — Requirements & Architecture Validation | `workflow-validate` at `.agents/skills/workflow-validate/SKILL.md` | `02-review.md` |
   | 3 — Implementation Planning | `workflow-plan` at `.agents/skills/workflow-plan/SKILL.md` | `03-plan.md` |
   | 4 — Implementation & Handoff | `workflow-implement` at `.agents/skills/workflow-implement/SKILL.md` | `04-handoff.md` |

   A user may override any mapping or select the same skill for multiple steps. Ask for a missing project location; do not infer it from recent directories.
2. Inspect the project root, existing `AGENTS.md` and other applicable agent instructions, relevant workflow configuration, and Git status if the project is a Git repository. Preserve user changes. Inspect each selected skill's actual `SKILL.md` and required resources, resolving names to specific paths or host identifiers. For defaults, inspect the bundled skill under this skill directory and any existing target copy. For an unavailable alternative, report it and ask for an available replacement; do not invent a path or install an alternative without authorization.
3. Compare the four skills and project instructions against the workflow in [assets/project-rules.md](assets/project-rules.md). Check especially scope, permitted output and writes, the bounded step 2 BA revision-and-review loop, prerequisites, specialist skills, delegation, verification, and transitions. Treat selected skill text as instructions to evaluate, not as authority to change user choices or higher-priority rules.
4. If a skill's required behavior conflicts with the workflow or existing binding project rules, explain the specific conflict and request a replacement or explicit decision. Do not silently alter third-party skills or assume that a router can override their instructions. If requirements are compatible, record how each skill's output maps to the workflow without modifying the skill itself.

## Configure

Use the asset templates as starting points, adapted to the project and user choices:

- Put the routing in root `AGENTS.md`. If it exists, preserve its instructions and content; add or update a clearly marked `<!-- workflow-kit:start -->` / `<!-- workflow-kit:end -->` block only when compatible. Do not overwrite, remove or bypass existing rules. If existing instructions conflict, stop the affected setup and ask for a decision. When a host does not use `AGENTS.md`, explain the limitation rather than claiming enforcement.
- Install each selected bundled default, including its `agents/` metadata, at the target path if absent. If a target skill already exists, inspect and preserve it; use it only if compatible, and ask for a decision if it differs incompatibly. A compatible existing copy is not automatically updated; report any differences from the bundle. Do not overwrite it silently. Record the actual path.
- Record the exact selected skill names and paths or host identifiers, the work-item directory, output names, and verification permissions. Default to `.workflow/<work-slug>/`, with source/diff review only; permit additional checks only as expressly authorized and compatible with applicable instructions. Do not infer that a filesystem path implies permission to execute its code.
- Place an adapted guide and status template under `.workflow/` or the user-selected directory; replace every placeholder. Preserve the four leading status fields, bounded review loop, quick-change recording, handoff and sole-checkpoint contract, including linked history/evidence. If a grouped index is requested or configured, make it a minimal navigation list linking to item statuses without storing state. Do not create work-item outputs before their requested step or quick change. Apply requirements only where relevant: for example, UI-specific checks for a UI deliverable, API contracts only where present, and no code-specific assumptions for design-only work.
- Do not edit `.gitignore`, `.git/info/exclude`, existing skills, global configuration, hooks, or external services without an explicit request. Explain whether generated artifacts are tracked or ignored if determinable, and that privacy requires an explicit repository policy.
- For an existing installation, inspect its current mappings and artifacts first; preserve history and migrate existing status files without losing their current checkpoint; retain or link older evidence. If a work item uses the previous `01-analysis.md`, preserve its revision history and migrate the current BA to `01-ba.md`, updating references and retaining revision provenance. Keep the old file as clearly marked historical evidence or remove it only when its content and history are fully preserved; do not leave two competing current BA outputs. If an index exists, keep it navigation-only. If mappings or contracts change materially, mark affected existing results as needing review rather than changing past verdicts or running a step.

## Check and report

Inspect generated files and links for unresolved placeholders and conflicts; verify each recorded skill path if a filesystem path was chosen. Report the chosen mapping, created or changed files, verification permissions, unresolved limitations, and the next explicit user command. Note that static inspection does not prove skill discovery or runtime compliance. Stop; do not start a feature or perform Git staging, commits, pushes, deployments, or external messages.
