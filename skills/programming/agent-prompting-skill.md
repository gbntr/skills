# Agent Prompting Skill

## Purpose

Write prompts and instructions that make agents perform reliably.

## When to Use

Use for ChatGPT GPTs, Claude, Codex, OpenCode, Cursor, or generic LLM agents.

## Inputs

- Agent role.
- Task type.
- Required behavior.
- Files or knowledge to use.
- Constraints and validation.

## Procedure

1. Define the role and goal.
2. State operating rules and constraints.
3. List relevant knowledge files or context.
4. Describe the workflow.
5. Specify output format and validation.
6. Tell the agent what to avoid.

## Output Format

Use: role, behavior rules, workflow, output format, constraints.

## Quality Checklist

- Is the prompt tool-agnostic unless intentionally tool-specific?
- Are constraints explicit?
- Is validation included?

## Common Failures

- Writing personality instead of procedure.
- Loading too much unrelated context.
- Omitting acceptance criteria.
