# Tool-Agnostic Policy

## Purpose

This repository must work across ChatGPT, Claude, Codex, OpenCode, Cursor, and generic LLM agents.

## Rules

- Do not depend on one platform's hidden features.
- Write instructions in plain Markdown.
- Treat skills as procedures that any capable LLM can follow.
- Avoid tool-specific configuration files in this repository.
- When a tool has special abilities, use them as optional execution details, not as required behavior.
- Keep prompts portable and explicit.

## Practical Use

- In ChatGPT, upload only the recommended Knowledge files for the selected GPT.
- In Claude, Codex, OpenCode, or Cursor, read the relevant files before acting.
- In generic agents, paste the selected agent prompt and reference the skill files manually.
