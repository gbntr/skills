# Build Repository Spec

## Goal

Create a complete Markdown-only repository for reusable personal LLM agent skills, behavior guides, prompts, examples, and knowledge selection guidance.

## Repository Rules

- All files must be Markdown with the `.md` extension.
- All repository content must be written in English.
- Do not use YAML frontmatter.
- Do not create placeholder, empty, or TODO-only files.
- Keep the repository tool-agnostic and usable with ChatGPT, Claude, Codex, OpenCode, Cursor, and generic agents.

## Required Structure

The repository must include:

- `README.md`
- `agents/` with four agent profiles.
- `skills/` grouped into professor, creative, ideas, and programming categories.
- `shared/` with language, style, user, clarification, quality, output, tool, and knowledge policies.
- `specs/` with repository, agent behavior, and knowledge loading specifications.
- `examples/` with practical examples for each agent.
- `prompts/` with ChatGPT GPT Builder and generic agent prompts.

## Agent Profiles

Each agent profile must include purpose, best use cases, core behavior, response style, skill selection rules, workflow, anti-patterns, required knowledge files, and optional skills.

## Skill Format

Every skill file must include:

- Purpose.
- When to Use.
- Inputs.
- Procedure.
- Output Format.
- Quality Checklist.
- Common Failures.

## Knowledge Strategy

The repository is the canonical source. GPT Knowledge should load only the behavior base and most important skills for each GPT. Do not load the entire repository into one GPT.

## Validation

Before completion, verify required files, Markdown-only format, non-empty content, English-only content, no YAML frontmatter, required agent sections, required skill sections, usable prompts, and clear knowledge loading guidance.
