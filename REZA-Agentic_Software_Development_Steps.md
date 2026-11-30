# **Agentic Software Development Steps**



## **Phase 1: Basic Concept Design**



The goal of this phase is to settle what the product does, how it looks, and how it is built, before any code is written. The outputs are the inputs for every later phase.



a. Product definition

Describe how the product will behave: who it is for, what problem it solves, the user flows, the behavior of each feature, what is explicitly out of scope, and the open questions that still need an answer.

Output -> PRD (Product Requirements Document).



b. Initial product design

Start from rough sketches in Figma and have agents refine them into a well-structured design with one unified visual style. The design identifies the screens and flows, the reusable components, the variables, and the design tokens (color, type, spacing, radius, shadow, motion). Any state the sketches leave out, such as empty, loading and error, is added and flagged so it can be reviewed.

Output -> Structured Figma file and DESIGN.md.



c. System architecture proposal

Propose how the system will be built: the stack, the directory layout and feature folders, the boundaries between the two main directories, the data model, the key interfaces, and the invariants the system must always hold. The invariants are what the verification layer in Phase 2 will check. These documents are living and may change during development, but every change is recorded in them.

Output -> SDD (Software Design Document) and TSD (Technical Specification Document).



## **Phase 2: CI/CD Pipeline**



The pipeline is the contract between agents and the codebase. It is built before any feature, and every rule that can be enforced by a machine is enforced here, not in prose.



**CI levels.** Each project builds its pipeline at one level: Lite, Full or Professional. Lite holds only the gates that matter most. Full adds the remaining static and test gates, the verification layer and a staging path. Professional holds every gate. The steps below and in Phase 3 describe Professional.

| Gate | Lite | Full | Professional |
| --- | --- | --- | --- |
| `AGENTS.md` with its rules map, pointer files and a CodeGraph index | Yes | Yes | Yes |
| Protected default branch | Yes | Yes | Yes |
| Strict type and compiler settings | Yes | Yes | Yes |
| Lint, including the import ban between the two main directories | Yes | Yes | Yes |
| Unit and integration tests | Yes | Yes | Yes |
| Secrets kept in the hosting platform, never in the repository | Yes | Yes | Yes |
| Every correction becomes a gate | Yes | Yes | Yes |
| Lint against comments in code, hardcoded colors, sizes or fonts outside the token files, and timers or sleeps that hide races | No | Yes | Yes |
| Property-based tests for invariants | No | Yes | Yes |
| PR description check for the "Gates passed" and "Invariants verified" headings | No | Yes | Yes |
| Branch-name check in CI | No | Yes | Yes |
| AI verification layer on every PR, advisory | No | Yes | Yes |
| Preview deployment per PR, automatic deploy to staging, staging smoke tests | No | Yes | Yes |
| Documented rollback path before the first production release | No | Yes | Yes |
| Visual regression against the Figma design | No | No | Yes |
| Hook that rejects commits on a branch the agent does not own | No | No | Yes |
| Release readiness check before promotion | No | No | Yes |
| Gradual production release, risky behavior behind feature flags | No | No | Yes |
| Observability, with an owner for every alert | No | No | Yes |
| Rehearsed rollback | No | No | Yes |
| Incident log, each entry linked to the gate that prevents a repeat | No | No | Yes |

- Record the level at the top of `AGENTS.md`.
- A rule whose gate the level leaves out goes in the rules map as `prose only`, naming the level that adds the gate.
- A rule that depends on a gate the level leaves out applies once that gate is added. Below Full there is no verification layer, so no verdict is posted on PRs.
- Raising the level is a gate change. It gets its own branch and PR.
- Lowering the level removes gates. Do it only when the user asks for it in words, and never inside a feature PR.



a. Repository foundation

Scaffold the structure that the architecture documents (SDD/TSD) describe: one folder per feature, the two main directories, AGENTS.md as the single source of truth with a rules map (one row per rule: the mechanism that enforces it, the file that holds it and the command that checks it), and thin pointer files for each agent (CLAUDE.md, GEMINI.md). Skills and rules live in a tool-neutral location. The codebase is indexed with CodeGraph, and AGENTS.md holds two working rules for every agent: query CodeGraph before searching or reading files, and back every claim with evidence gathered in the session (command output, test result, file path and line, or reproduction).

Output -> Scaffolded repository, AGENTS.md with its rules map.



b. Static analysis gates

Configure strict type checking and compiler settings, the linter, and custom lint rules for the project's hard rules: import bans between the two main directories, no comments in code, no hardcoded colors, sizes or fonts outside the design token files, no timers or sleeps used to hide races. Each gate is proven by committing a deliberate violation, watching CI fail, then removing it.

Output -> Lint, type and compiler configuration with a failing-then-passing proof for each rule.



c. Test gates

Unit and integration tests for behavior, property-based tests for invariants, and visual regression against the Figma design (screenshot comparison with an agreed tolerance). Tests run on every PR and block merge on failure.

Output -> Test runner configuration, visual regression baseline taken from DESIGN.md and Figma.



d. Verification layer

An AI orchestrator job runs on every PR. It reads the PR's stated goal, its diff and the invariants listed in the SDD/TSD, checks that the change meets the goal and nothing more, hunts for bugs that the diff shows, and checks that every invariant the change touches has a test. Its findings are structured and posted on the PR. The job is advisory: a failed verdict marks it red but never blocks merge, so a missing or changed AI provider cannot stop delivery. Human review reads the verdict and sees only what the earlier layers could not catch.

Output -> Orchestrator job, invariants list.



e. Branch and PR policy, enforced mechanically

Protected default branch. Branch-name check in CI (`<agent>/<feature-folder>`). A hook that rejects commits on a branch the agent does not own. One owner per branch and one feature folder per active branch. A PR opens only for a completed change: a whole feature, a single cross-folder refactor, or a gate change. Branches are deleted after merge.

Output -> Branch protection rules, hooks, CI branch checks.



f. Continuous delivery

Every PR gets a preview deployment for review. Merge to the default branch deploys to staging automatically. Production promotion is a deliberate step with a tested rollback path. Risky behavior ships behind feature flags.

Output -> Deployment pipeline, preview, staging and production environments, rollback procedure.



g. Feedback loop

Whenever an agent is corrected, the correction becomes a gate (lint rule, type constraint, test or structural change). A prose rule is added only when no mechanical option exists, and the reason is recorded.

Output -> A running log of corrections, each linked to the gate that now prevents it.



Reporting rule: pipeline results and PRs are described by gates passed and invariants verified, never by lines of code or diff size.



## **Phase 3: Deployment**



The goal of this phase is to ship safely and learn from production. The pipeline from Phase 2 does the mechanical work, and the human decides when production is promoted.



a. Environments and configuration

Define the preview, staging and production environments. Every environment is built from the same pipeline and differs only in configuration. Secrets and environment variables are managed in the hosting platform, never committed to the repository. A gate rejects commits that contain secrets.

Output -> Environment definitions, configuration inventory.



b. Release readiness

Before promotion, confirm that all gates passed, the verification layer ran on every included PR and its verdicts were read, every touched invariant has a passing test, the release delivers the PRD flows it claims, visual regression is clean against the design, and no feature is half-built behind the release. The result is a checklist that the pipeline fills in, not a judgment call.

Output -> Release readiness report generated by the pipeline.



c. Staging

Every merge to the default branch deploys to staging automatically. Smoke tests run against the live staging deployment, covering the critical flows from the PRD.

Output -> Staging deployment, smoke test results.



d. Production promotion

Promotion to production is a deliberate step approved by a human, which is the fifth layer. Release gradually where the platform allows it, and ship risky behavior behind feature flags so it can be turned off without a redeploy.

Output -> Production release, flag states.



e. Observability

Track runtime errors, logs, performance and usage from the first release. Alerts are defined for the critical flows and each alert names its owner. Agents may read this data to diagnose problems, but production changes still go through the normal branch and PR rules.

Output -> Error and log monitoring, alert rules, usage analytics.



f. Rollback

A tested rollback path exists before the first production release, and rollback is faster than a forward fix. When something breaks, roll back first, then diagnose the root cause. Quick fixes are not allowed in production either.

Output -> Documented and rehearsed rollback procedure.



g. Feedback loop

Every production incident or defect gets a root cause. The root cause becomes a gate (lint rule, type constraint, test, invariant check), and the PRD, SDD and TSD are updated if the behavior or design was wrong. A prose rule is added only when no mechanical option exists.

Output -> Incident log with each entry linked to the gate or document change that prevents a repeat.



Reporting rule: releases are described by gates passed, invariants verified and flags changed, never by lines of code or diff size.













