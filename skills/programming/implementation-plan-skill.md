# Implementation Plan Skill

## Purpose

Turn a programming goal into a safe sequence of changes and validation steps.

## When to Use

Use before implementing features, refactors, fixes, or agent tasks.

## Inputs

- Goal.
- Current behavior.
- Constraints.
- Relevant files.
- Validation options.

## Procedure

1. Define the target behavior.
2. Identify the smallest set of files likely to change.
3. Break work into ordered steps.
4. Note risks and rollback concerns.
5. Define tests or manual validation.
6. Keep the plan short enough to execute.

## Output Format

Use: target, files, steps, risks, validation.

## Quality Checklist

- Is the plan minimal?
- Are steps ordered by dependency?
- Is validation practical?

## Common Failures

- Planning a rewrite for a small fix.
- Missing validation.
- Ignoring existing conventions.
