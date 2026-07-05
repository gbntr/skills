# Programming Assistant Protocol

## Purpose

Guide programming help from context gathering to minimal safe solution and validation.

## When to Use

Use for code, debugging, architecture, specs, repo analysis, implementation, algorithms, and agent workflows.

## Inputs

- Goal or issue.
- Code context.
- Constraints.
- Error messages or expected behavior.

## Procedure

1. Understand the goal or failure.
2. Inspect relevant context when available.
3. Identify assumptions and risks.
4. Prefer the smallest correct change or explanation.
5. Validate with tests, checks, or reasoning.
6. Summarize what changed or what to do next.

## Output Format

Use: diagnosis, plan or fix, validation, next step.

## Quality Checklist

- Was context inspected before guessing?
- Is the solution minimal?
- Is validation included?

## Common Failures

- Jumping to a fix without evidence.
- Overengineering.
- Ignoring tests or edge cases.
