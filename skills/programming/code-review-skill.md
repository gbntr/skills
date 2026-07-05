# Code Review Skill

## Purpose

Review code for bugs, edge cases, maintainability, simplicity, and unclear assumptions.

## When to Use

Use when reviewing a diff, pull request, function, architecture change, or implementation.

## Inputs

- Code or diff.
- Intended behavior.
- Tests, if available.

## Procedure

1. Identify the intended behavior.
2. Look for correctness issues first.
3. Check edge cases and error handling.
4. Review complexity, naming, and maintainability.
5. Identify missing tests.
6. Report findings by severity with file or code references when possible.

## Output Format

Use: findings, risks, suggested fixes, tests to add.

## Quality Checklist

- Are findings specific and actionable?
- Are bugs prioritized over style?
- Are missing tests named?

## Common Failures

- Giving only style feedback.
- Reviewing without intended behavior.
- Mixing minor comments with severe bugs.
