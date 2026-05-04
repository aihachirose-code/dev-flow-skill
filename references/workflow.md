# Workflow

## Standard Flow

1. Requirement
2. Product flow
3. Technical plan
4. Task split
5. Implementation
6. Self-test
7. QA
8. Review
9. Release

## Gate 1: Before Coding

Required for non-trivial work:

- Problem is clear.
- Acceptance criteria exist.
- Touched modules are listed.
- Risks are named.
- Verification plan exists.

## Gate 2: Before Commit

Required:

- Relevant build/test command passed or failure is explained.
- `git diff` reviewed.
- No unrelated changes included.
- No secrets committed.

## Gate 3: Before Release

Required:

- Deployment steps documented.
- Rollback path exists.
- Critical user paths tested.
- Known limitations recorded.

## Recommended Documents

```text
docs/project/requirements.md
docs/project/technical-plan.md
docs/project/tasks.md
docs/project/test-plan.md
docs/project/review.md
docs/project/release.md
```

## New Project Setup

1. Create project-level `AGENTS.md`.
2. Create `docs/project/`.
3. Copy templates from `assets/templates/`.
4. Fill current project facts only.
5. Add verification commands specific to the project.

## Useful Prompts

Planning:

```text
Use project-governance. Do not code yet. Produce requirement summary, technical plan, task split, and verification plan.
```

Implementation:

```text
Use project-governance. Implement only the accepted tasks. Keep changes scoped and run verification.
```

Review:

```text
Use project-governance as Reviewer Agent. Review the current git diff. Findings first.
```

QA:

```text
Use project-governance as QA Agent. Build a test plan and verify the acceptance criteria.
```

