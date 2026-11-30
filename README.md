# Agent Skills and Workflows

A collection of prompts, workflows and agent skills for agentic software development. Projects start as product design concepts in Figma and move through design, a CI/CD pipeline and deployment, with agents doing the implementation inside clear constraints.

## Contents

| File | Use it when | What it covers |
| --- | --- | --- |
| [Agentic Software Development Steps](REZA-Agentic_Software_Development_Steps.md) | You want the whole picture | The end-to-end workflow and the output of every step |
| [Initial build prompt](prompts/for-initial-build.md) | You are starting a new project from a Figma design | Design reading, foundation, design system, features, correction loop |
| [Existing code prompt](prompts/for-existing-code.md) | You already have a repository | Audit, ranked plan, then implementation after approval |
| [PR review skill](skills/2d-pr-review/SKILL.md) | You are adding or running the AI review stage of a pipeline | The review job, checklist, JSON verdict, PR template and templates to copy |

Skills live in `skills/`. Each folder starts with its workflow phase and step, such as `2d`, so the folders stack in workflow order.

## Workflow

| Phase | Goal | Main outputs |
| --- | --- | --- |
| 1. Basic concept design | Settle what the product does, how it looks and how it is built before writing code | PRD, structured Figma file, DESIGN.md, SDD, TSD |
| 2. CI/CD pipeline | Build the contract between agents and the codebase before any feature | AGENTS.md, static analysis, test and verification gates, branch policy, delivery pipeline |
| 3. Deployment | Ship safely and learn from production | Environments, staging, production promotion, observability, rollback, incident log |

## How to use

### New project

1. Copy [for-initial-build.md](prompts/for-initial-build.md) into your agent.
2. Fill in the inputs: Figma URL, stack, the two main directories and the agents in use. The stack and directories can be left for the agent to propose.
3. Answer the open questions after the design is read.
4. Approve the foundation proposal before anything is built.

### Existing repository

1. Copy [for-existing-code.md](prompts/for-existing-code.md) into an agent working in that repository.
2. Review the audit table and the ranked change list.
3. Approve the plan before implementation starts.

## Core principles

Both prompts share these:

- **Lowest layer first.** Solve each problem at the most deterministic layer that can handle it: codebase structure, then static analysis, then AI verification, then prose, then human review.
- **Corrections become gates.** Every correction turns into a lint rule, type constraint or structural change. Prose is added only when no mechanical option exists.
- **No quick fixes.** Fix the root cause, never hide a race behind timers, sleeps, retries or polling.
- **One owner per branch.** One agent, one branch, one feature folder.
- **Pull requests only for completed changes.**
- **Agent-neutral.** `AGENTS.md` is the single source of truth, and agent-specific files only point to it.

Claude does the implementation and Antigravity is used for review.

## Scope of this repository

This repository holds only skills and Markdown, so it has no advanced verification of its own. The gates described in the workflow and prompts apply to the projects that use them.

## Adding a skill

Give each skill its own folder with a `SKILL.md` file:

```
skills/
  <step>-<skill-name>/
    SKILL.md
```

Start `SKILL.md` with frontmatter that tells an agent when to use it:

```markdown
---
name: <step>-<skill-name>
description: <what the skill does and when to use it>
---
```

Keep skills tool-neutral so any coding agent can use them.
# factory-skill
