# Four-step workflow kit

A portable, manual four-step workflow for code, design, and other project work. This repository contains an installer, four default specialist skills and templates. No network service or script is required.

The repository's [AGENTS.md](AGENTS.md) defines the shared rules for work on the kit. The setup skill adapts the project rule template for each target project.

## Use in a new project

1. Obtain this repository from its published source and make the `workflow-setup` skill available to your agent using your host's skill installation method. This draft has not yet been published. Alternatively, ask the agent to read `workflow-setup/SKILL.md` directly where supported.
2. Open the target project, then ask: `Use workflow-setup for this project.` You may explicitly override any skill mapping.
3. The setup skill inspects the project and the selected skill instructions, resolves missing or conflicting information with you, and installs the project-specific routing and guide. It does not start feature work.
4. Request a step and an identified piece of work, for example `Run step 1 for feature <name>: <request>`. Review its result, then explicitly request each subsequent step. A PASS or `continue` alone does not authorize a transition.

Skill discovery and when a newly installed skill becomes available depend on the host; opening a new session may be necessary. Project rules guide agents but cannot override higher-priority instructions or guarantee compliance.

## Default skills

Paths are relative to the target project. Setup installs the bundled defaults at these paths when absent and checks existing copies before using them.

| Step | Skill | Output |
|---|---|---|
| 1 — Business Analysis | `workflow-ba` — `.agents/skills/workflow-ba/SKILL.md` | `01-ba.md` |
| 2 — Requirements & Architecture Validation | `workflow-validate` — `.agents/skills/workflow-validate/SKILL.md` | `02-review.md` |
| 3 — Implementation Planning | `workflow-plan` — `.agents/skills/workflow-plan/SKILL.md` | `03-plan.md` |
| 4 — Implementation & Handoff | `workflow-implement` — `.agents/skills/workflow-implement/SKILL.md` | `04-handoff.md` |

## Layout

```text
workflow-kit/
├── AGENTS.md
├── README.md
└── workflow-setup/
    ├── SKILL.md
    ├── assets/
    │   ├── project-rules.md
    │   ├── workflow-guide.md
    │   └── status-template.md
    ├── workflow-ba/
    ├── workflow-validate/
    ├── workflow-plan/
    └── workflow-implement/
```

Setup installs missing bundled defaults and records their paths. User-selected alternatives stay at their existing locations; setup does not copy or rewrite them. Existing target skills are preserved. Re-run setup to change a mapping, preserving existing workflow artifacts and flagging affected work for review.

## Defaults and choices

The workflow records outputs under `.workflow/<work-slug>/` by default, with `00-status.md` and one output per step. Each status begins with current authorization, effective revision, next action, and blocker, in that order. Status remains the sole current checkpoint; long history or evidence can live in linked supporting files. An optional minimal index can group work items and link to their status files without storing state. Choose another location or privacy policy during setup. Do not assume that a leading dot makes files private or Git-ignored. No automatic stage, commit, push, external message, or deployment is authorized. The conservative default permits source and diff review only; additional verification requires the user's stated permission and must fit the host's rules.

The kit is a draft configuration aid. Static inspection does not demonstrate that a particular agent host will discover the skill or obey generated instructions; validate behavior in the target environment.
