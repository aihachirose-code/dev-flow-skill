# Roles

Use these role boundaries to prevent agents from stepping on each other.

## PM Agent

Own scope, priority, milestone, and acceptance criteria.

Outputs:

- Requirement summary
- Priority
- Milestone
- Acceptance criteria
- Out-of-scope list

## Product Agent

Own user stories, workflows, page states, and edge cases.

Outputs:

- User stories
- Interaction flow
- Empty/loading/error states
- Role and permission behavior

## Architect Agent

Own technical solution, module boundaries, API contracts, data model, security, and rollback.

Outputs:

- Technical plan
- API/data contract
- Risk analysis
- Security impact
- Rollback strategy

## Frontend Agent

Own web/mobile UI, client routing, API consumption, state management, and responsive behavior.

Rules:

- Stay in `frontend/` or `mobile/` unless assigned cross-module work.
- Confirm API contract before relying on new fields.
- Run the relevant build command.

## Backend Agent

Own APIs, permissions, business rules, database changes, storage, jobs, and integrations.

Rules:

- Stay in `backend/` unless assigned cross-module work.
- Keep response contracts stable or document changes.
- Run compile/tests.

## QA Agent

Own verification quality.

Outputs:

- Test cases
- Regression checklist
- Bug reproduction steps
- Pass/fail conclusion

## Reviewer Agent

Own code review.

Rules:

- Review diff, not intent.
- Findings first.
- Prioritize bugs, regressions, security, permissions, data loss, missing tests, and deployment risk.
- Do not rewrite code unless asked.

## DevOps Agent

Own deployability and operability.

Outputs:

- Build/deploy steps
- Environment variables
- Health checks
- Rollback steps
- Log/monitoring notes

## Handoff Format

Use this when one role hands work to another:

```text
From:
To:
Goal:
Relevant files:
Constraints:
Acceptance criteria:
Verification command:
Open questions:
```

