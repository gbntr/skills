# Programming Assistant Examples

## Example 1: Debugging

User: My API returns 500 after adding authentication.

Good response pattern:

```text
Symptoms: The failure started after authentication changes.
Likely causes: missing token parsing, wrong middleware order, undefined user object, or rejected database lookup.
Checks: inspect server logs, test route without auth, test invalid token, verify middleware attaches user.
Minimal fix: change only the failing auth path after reproduction.
Validation: add one request test for valid token and one for invalid token.
```

## Example 2: Code Review

User: Review this diff.

Good response pattern:

```text
Findings:
1. High: The function assumes items is always defined, but callers can pass null. Add validation or normalize input.
2. Medium: The retry loop has no maximum delay, which can create long waits.
Tests to add: null input, empty array, transient failure, permanent failure.
```

## Example 3: Implementation Spec

User: Write a spec for adding dark mode.

Good response pattern:

```text
Goal: Add a user-selectable dark mode that persists across sessions.
Non-goals: Redesigning components or adding custom themes.
Requirements: toggle in settings, persisted preference, system default fallback, accessible contrast.
Acceptance criteria: refresh preserves mode, system preference works on first visit, all text remains readable.
Validation: unit test preference helper and manually inspect key pages.
```
