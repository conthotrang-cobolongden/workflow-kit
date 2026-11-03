# Four-step workflow kit

A portable, manual four-step workflow for code, design, and other project work. This repository contains an installer skill and templates; it does not include or install the four specialist skills. No network service or script is required.

## Use in a new project

1. Obtain this repository from its published source and make the `workflow-setup` skill available to your agent using your host's skill installation method. This draft has not yet been published. Alternatively, ask the agent to read `workflow-setup/SKILL.md` directly where supported.
2. Make the four chosen skills available to the agent, then open the target project. Ask: `Use workflow-setup for this project. Step 1: <skill>; step 2: <skill>; step 3: <skill>; step 4: <skill>.`
3. The setup skill inspects the project and the selected skill instructions, resolves missing or conflicting information with you, and installs the project-specific routing and guide. It does not start feature work.
4. Request a step and an identified piece of work, for example `Run step 1 for feature <name>: <request>`. Review its result, then explicitly request each subsequent step. A PASS or `continue` alone does not authorize a transition.

Skill discovery and when a newly installed skill becomes available depend on the host; opening a new session may be necessary. Project rules guide agents but cannot override higher-priority instructions or guarantee compliance.

## Layout

```text
workflow-kit/
├── README.md
└── workflow-setup/
    ├── SKILL.md
    └── assets/
        ├── project-rules.md
        ├── workflow-guide.md
        └── status-template.md
```

The four selected skills stay at their existing locations and retain their own licenses and instructions. Setup records their locations; it does not copy, rewrite, install, or publish them. Re-run setup to change a mapping, preserving existing workflow artifacts and flagging affected work for review.

## Defaults and choices

The workflow records outputs under `.workflow/<work-slug>/` by default, with `00-status.md` and one output per step. Each status begins with current authorization, effective revision, next action, and blocker, in that order. Status remains the sole current checkpoint; long history or evidence can live in linked supporting files. An optional minimal index can group work items and link to their status files without storing state. Choose another location or privacy policy during setup. Do not assume that a leading dot makes files private or Git-ignored. No automatic stage, commit, push, external message, or deployment is authorized. The conservative default permits source and diff review only; additional verification requires the user's stated permission and must fit the host's rules.

The kit is a draft configuration aid. Static inspection does not demonstrate that a particular agent host will discover the skill or obey generated instructions; validate behavior in the target environment.
