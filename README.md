# Workflow Kit

[English](README.md) · [Tiếng Việt](README.vi.md)

### Give your AI agent a plan. Give your project a memory.

Workflow Kit is a portable set of agent skills for turning an idea into a reviewed plan, implementing it with clear boundaries, and keeping the context in your project. For smaller changes, it offers a lightweight path that records what happened without running the full workflow.

**Four deliberate steps. One folder per work item. Context that can outlive a chat.**

```text
  IDEA              REVIEW              PLAN              BUILD
   │                   │                  │                  │
   ▼                   ▼                  ▼                  ▼
 Understand   ───►  Challenge   ───►  Prepare   ───►  Implement
 the problem        and refine         the handoff      and record
                        ▲
                        └── revise and review when needed

  QUICK CHANGE  ────────────────────────────────────►  Record & continue
```

> Workflow Kit provides instructions and project artifacts, not a workflow engine. Agent behavior, skill discovery, permissions, and available tools depend on the host and project configuration.

## Why use it?

AI-assisted work can move fast, but important context often gets buried in chat: why a decision was made, which plan was approved, what changed, and what still needs verification. Workflow Kit keeps those details next to the project and makes them available to the next session—or another agent.

- **Plan before implementation.** Separate requirements, review, planning, and execution when the work needs it.
- **Keep the review loop moving.** Step 2 can revise and re-review resolvable findings without asking you to manually restart step 1.
- **Stay creative.** Explore product and design directions where they matter, and carry the intent into the plan.
- **Record the small stuff.** Skip the four steps for an explicitly requested quick change and still leave a concise record.
- **Hand work over.** Give another agent a plan with the decisions, constraints, source pointers, and acceptance criteria it needs.
- **Stay in control.** Steps remain explicit, work is sequential by default, and step 4 proposes subagents for your consideration before using them.

## Quick start

Open the project where you want to use the workflow and ask your agent:

```text
Read workflow-setup/SKILL.md in this repository and set up Workflow Kit
for the current project:

https://github.com/conthotrang-cobolongden/workflow-kit
```

The agent needs access to the repository, including the setup skill's bundled assets and skills. If it cannot access the URL, make this repository available locally and point it to [`workflow-setup/SKILL.md`](workflow-setup/SKILL.md). Depending on the host, you can also install `workflow-setup` using its skill installation mechanism and ask the agent to use it.

Setup inspects the project, existing instructions, and selected skills; then it adapts the workflow rules and guide for that project. By default, it installs the four bundled skills in the project's `.agents/skills/` directory when they are absent. It preserves existing instructions and skill copies, and reports conflicts rather than silently replacing them. Setup does not start feature work.

After setup, request the first step for a specific work item:

```text
Run step 1 for coffee-storefront:
Create a coffee shop website where customers can browse products and add them to a cart.
```

Then request each next step when you're ready:

```text
Run step 2 for coffee-storefront, reviewing the current BA revision.
Run step 3 for coffee-storefront, based on the current PASS review.
Run step 4 for coffee-storefront using plan revision 1.
```

The examples are prompts, not terminal commands. Use the actual revision produced by the preceding step. Skill availability and discovery vary by host; a new session may be needed after installation.

## The workflow

| Step | Focus | Output |
| --- | --- | --- |
| **1 · Understand** | Define the problem, scope, relevant decisions, and acceptance criteria. Explore product or design directions when useful. | `01-ba.md` |
| **2 · Challenge** | Review the analysis against evidence, constraints, and existing architecture. Return `PASS` or `NEEDS_REVISION`. | `02-review.md` |
| **3 · Plan** | Translate the reviewed requirements into an implementable plan, with responsibilities, tasks, checks, and context for a different agent. | `03-plan.md` |
| **4 · Build** | Implement the requested plan revision and hand off what changed, what was checked, and what remains. | `04-handoff.md` |

Every step is explicitly requested, with one exception: **step 2 includes a bounded revision loop**. When review findings can be resolved from the request and existing evidence, the agent may revise the BA and review it again, up to two cycles per step 2 request. It preserves prior verdicts, stops when a material decision or evidence is missing, and waits for a step 3 request after a `PASS`.

A `PASS` applies to the recorded BA revision and is not a claim of runtime verification. Material input changes can make dependent outputs stale; their evidence is preserved.

## Your project, your memory

By default, each work item gets its own directory:

```text
.workflow/
└── coffee-storefront/
    ├── 00-status.md      # Current authorization, revisions, next action, blocker
    ├── 01-ba.md          # Problem, requirements, decisions, acceptance criteria
    ├── 02-review.md      # Review findings and verdict for a specific BA revision
    ├── 03-plan.md        # Implementation plan and start-here handoff
    ├── 04-handoff.md     # Actual work, evidence, checks, and remaining risks
    └── quick-changes.md  # Concise records for changes outside the four steps
```

Files are created as needed, not all at once. `00-status.md` is the single current checkpoint; supporting files can hold longer history or evidence. An optional index can link to work items without duplicating their state.

### Quick changes

For a small, clear request, you can explicitly skip the four steps:

```text
For coffee-storefront, update the product card button spacing.
Skip the four-step workflow, but record the change.
```

The agent makes the authorized change and records the request, changed files, checks and results, and remaining risks in `quick-changes.md`. It updates the work item's status and flags outputs that are materially invalidated. A separate change can have its own work item; if the right association is unclear, the agent asks. You can explicitly request no quick-change record.

### Pick up where you left off

```text
Resume step 4 for coffee-storefront from its status.
```

The agent reconciles the checkpoint with the actual workspace and resumes only within the existing authorization. The plan's **start-here** section helps a different agent understand the goal, decisions, source links, baseline, tasks, acceptance criteria, and verification constraints. It is a handoff, not a substitute for access to the workspace, tools, or missing conversation.

## Subagents, verification, and boundaries

Workflow Kit defaults to **sequential work**. At step 4, an agent can propose a subagent for a clearly independent task, explaining the expected benefit, likely token and coordination costs, number of agents, and their permissions. It waits for your agreement before dispatching them; if you decline, it continues sequentially. Higher-priority host instructions still apply.

The default setup permits **source and diff review only**. Additional checks require your explicit authorization and must follow project and host rules. The agent reports the checks it actually performed and distinguishes implementation from verified behavior.

The kit does not authorize automatic staging, commits, pushes, deployment, publication, or external messages. It does not infer privacy from `.workflow/` or alter ignore rules for you. Choose how task artifacts are stored and shared, and keep secrets out of them.

## Customization and updates

During setup, you can select different skills for the four steps, choose another work-item location, and set a verification policy compatible with your project and host. Setup compares selected skills with the workflow and reports conflicts rather than assuming it can override them.

Each project has its own configured rules and, by default, its own copies of the bundled skills. **Updating this repository does not automatically update projects already set up.** Re-run setup to inspect an existing installation or change mappings: existing skill copies and work-item history are preserved, differences are reported, and incompatible changes require a decision. Do not assume that re-running setup silently upgrades an existing skill.

## Inside the kit

```text
workflow-kit/
├── AGENTS.md                       # Rules for work on this repository
└── workflow-setup/
    ├── SKILL.md                    # Project setup and migration instructions
    ├── assets/
    │   ├── project-rules.md        # Project routing template
    │   ├── workflow-guide.md       # Usage and handoff guide template
    │   └── status-template.md      # Current checkpoint template
    ├── workflow-ba/                # Step 1: requirements and discovery
    ├── workflow-validate/          # Step 2: review and revision loop
    ├── workflow-plan/              # Step 3: implementation planning
    └── workflow-implement/         # Step 4: implementation and handoff
```

Start with the [setup skill](workflow-setup/SKILL.md), explore the [workflow guide template](workflow-setup/assets/workflow-guide.md), or inspect the individual skill instructions.

---

**Built for work that deserves both momentum and a paper trail.**
