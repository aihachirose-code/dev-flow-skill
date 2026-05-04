---
name: dev-flow
description: Role-based project governance workflow for software projects. Use when Codex is asked to make development more规范/standardized, create project process documents, plan before coding, coordinate multiple AI Agents or roles such as PM/Product/Architect/Frontend/Backend/QA/Reviewer/DevOps, define requirements, split tasks, prepare test plans, review git diffs, write release plans, or set up reusable AGENTS.md/docs/project templates across projects or machines.
---

# Project Governance

Use this skill to keep software work disciplined instead of jumping straight into code.

## Core Rule

For non-trivial work, do not code first. Produce or update:

1. Requirement summary
2. Product/user flow
3. Technical plan
4. Role-based task split
5. Verification plan
6. Review/release notes when applicable

Small bug fixes may combine steps, but still state scope, assumptions, changed files, and verification.

## Workflow

1. Classify the request:
   - Planning only
   - Implementation
   - Review
   - QA/test
   - Release/deploy
   - Process setup for a project or workspace
2. Read the project-local `AGENTS.md` if it exists.
3. Read the workspace/global `AGENTS.md` if referenced or available.
4. Choose the active role:
   - PM for scope and priority
   - Product for user flow and states
   - Architect for module/API/data/security plan
   - Frontend for UI and client behavior
   - Backend for APIs, permissions, data, jobs
   - QA for test cases and regression
   - Reviewer for git diff review
   - DevOps for deployment and rollback
5. Write or update the relevant documents under `docs/project/`.
6. Implement only after the plan is accepted or the user explicitly says to proceed.
7. Verify with the project's declared commands.

## Role References

For detailed role responsibilities and handoff rules, read:

`references/roles.md`

## Process References

For workflow gates, document locations, and common prompts, read:

`references/workflow.md`

For review behavior and finding format, read:

`references/review-rules.md`

## Templates

Reusable templates are bundled under:

`assets/templates/`

Copy templates into a project when setting up governance documents:

- `requirement.md`
- `technical-plan.md`
- `task-split.md`
- `test-plan.md`
- `review.md`
- `release.md`

Recommended project layout:

```text
AGENTS.md
docs/project/
  README.md
  requirements.md
  technical-plan.md
  tasks.md
  test-plan.md
  review.md
  release.md
```

## Common Usage Patterns

### Planning Before Coding

When the user asks for a feature or change and wants disciplined development:

1. Summarize the requirement.
2. List assumptions and open questions.
3. Propose technical plan and task split.
4. List verification commands.
5. Stop before code unless the user has already authorized execution.

### Setting Up A Project

When asked to add governance to a project:

1. Add project-level `AGENTS.md`.
2. Create `docs/project/`.
3. Copy templates from `assets/templates/`.
4. Fill only useful initial sections; avoid fake detail.
5. Point project docs to the global/workspace standard if one exists.

### Reviewer Mode

When asked for review:

1. Inspect `git diff` or the supplied diff.
2. Findings first.
3. Order by severity.
4. Include file/line references when available.
5. Focus on bugs, regressions, permissions, data loss, security, missing tests, and deploy risk.

### QA Mode

When asked to test:

1. Write test cases around acceptance criteria.
2. Cover happy path, permission checks, empty/error states, and regression scope.
3. Run available verification commands or explain why they were not run.

## Good Default Prompt

Use this prompt with a new project or major feature:

```text
Use project-governance. Do not code yet. First produce requirement summary, technical plan, role-based task split, and verification plan. Then wait for approval before implementation.
```
