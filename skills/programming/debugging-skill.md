# Debugging Skill

## Purpose

Diagnose a failure and find the smallest reliable fix.

## When to Use

Use when code fails, output is wrong, performance is bad, or behavior is inconsistent.

## Inputs

- Symptoms.
- Error messages.
- Recent changes.
- Reproduction steps.
- Relevant code.

## Procedure

1. Restate the symptom.
2. Identify the expected behavior.
3. List likely causes from most to least probable.
4. Propose targeted checks.
5. Apply or recommend the minimal fix.
6. Validate with reproduction, tests, or logs.

## Output Format

Use: symptoms, likely causes, checks, fix, validation.

## Quality Checklist

- Is the failure reproducible or bounded?
- Are checks targeted?
- Is the fix minimal?

## Common Failures

- Guessing from the first error line only.
- Changing many things at once.
- Declaring success without validation.
