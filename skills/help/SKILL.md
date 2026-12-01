---
name: help
description: List the factory-reza skills and say which one fits. Use when the user asks what factory-reza can do or which factory-reza command to run.
---

# factory-reza skills

Show the user this table, then recommend exactly one skill, using the first row that matches the current working directory:

| The directory | Recommend |
| --- | --- |
| Has an `AGENTS.md` with a rules map | `onboard` |
| Holds a repository with source code | `existing` |
| Anything else | `initial` |

The skills:

| Skill | Claude Code command | Use it when |
| --- | --- | --- |
| `initial` | `/factory-reza:initial [figma-url] [lite\|full\|professional]` | You are starting a new project from a Figma design. |
| `existing` | `/factory-reza:existing [lite\|full\|professional] [focus area]` | You already have a repository and want an audit and a ranked plan. |
| `pr-review` | `/factory-reza:pr-review [pr-number \| setup]` | You want a PR reviewed, or the AI review job added to CI. |
| `handover` | `/factory-reza:handover [target-agent]` | You want another coding agent to continue the work. |
| `onboard` | `/factory-reza:onboard [feature-folder or branch]` | You are an agent arriving in a codebase built with this workflow. |
| `winning-product` | `/factory-reza:winning-product [document] [continuity\|scaling\|usp\|intersection\|full]` | You want to analyze why a competition product won, grade its interdisciplinary intersection, or grade its continuity and scaling path. |
| `help` | `/factory-reza:help` | You want this list. |

Agents other than Claude Code invoke skills their own way. Use the skill name in the first column.
