# Review Rules

Use this file when acting as Reviewer Agent.

## Output Order

1. Findings
2. Open questions or assumptions
3. Verification gaps
4. Short summary

## Severity

- Critical: data loss, auth bypass, deploy-breaking issue, security exposure
- High: user-facing regression, permission bug, failed core flow
- Medium: edge-case bug, missing important validation, fragile integration
- Low: maintainability concern with limited risk

## Finding Format

```text
[Severity] file:line - Issue
Why it matters.
Suggested fix.
```

## Review Focus

- Permission and role separation
- Direct public access to private data
- Broken API contracts
- Missing database migration/backfill
- Incorrect deployment path or proxy rule
- File/storage URL exposure
- Race conditions or async task failures
- Missing test/build verification
- Unrelated changes mixed into the diff

## Do Not

- Do not praise before findings.
- Do not rewrite large sections unless asked.
- Do not focus on style unless it affects correctness or maintainability.
- Do not approve without checking verification evidence.

