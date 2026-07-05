# Personal LLM Agent Skills Repository

This repository is a Markdown-only library of reusable agent profiles, skills, prompts, examples, and shared behavior guides for personal LLM agents.

It is tool-agnostic and can be used with ChatGPT, Claude, Codex, OpenCode, Cursor, and generic LLM agents.

## Conceptual Model

```text
GitHub repository = canonical source of all skills
GPT Knowledge = small runtime package for each GPT
Agent instruction = behavior selector
Skill file = procedural method
Examples = calibration data
Shared guides = reusable operating rules
```

## Agents

The repository defines four main agents:

| Agent | Main Use |
| --- | --- |
| Universal Professor | Study, explanations, exams, math, physics, programming learning |
| Creative Director | Photo critique, design, image prompts, slides, T-shirt art, visual planning |
| Idea Sparring Partner | Decisions, tradeoffs, project thinking, scope reduction |
| Programming Assistant | Debugging, code review, architecture, specs, implementation planning |

## How to Use

1. Pick the agent that matches the task.
2. Read the agent file in `agents/`.
3. Load only the shared files and core skills recommended for that agent.
4. Use extra skills from `skills/` only when the request needs them.
5. Use files in `examples/` to calibrate answer style.
6. Use files in `prompts/` when creating GPTs or generic agents.

## Repository Skills vs GPT Knowledge

The full repository is the source of truth. GPT Knowledge should be small.

Do not upload the entire repository into one GPT. Upload only the common behavior files, the chosen agent profile, and that agent's most important runtime skills. Keep optional skills in the repository and consult them only when needed.

## Recommended Knowledge Loading Strategy

Use `shared/knowledge-selection-guide.md` before creating a GPT. Use `shared/skill-index.md` to understand optional skills without loading the entire repository.

## Prompts

Use `prompts/chatgpt-gpt-builder/` for ChatGPT GPT Builder instruction fields.

Use `prompts/generic-agents/` for Claude, Codex, OpenCode, Cursor, or other LLM agents.

## Updating Skills

When updating a skill:

1. Keep it Markdown-only.
2. Keep it in English.
3. Preserve the required skill sections.
4. Make the procedure specific and testable.
5. Update examples or prompts if behavior changes.

## English-Only Repository Rule

All repository files must be written in English, including prompts, examples, comments, specs, filenames, and documentation. Chat with the user may default to PT-BR, but reusable artifacts stored here remain English.

## Extending the System

Add new skills only when a repeated workflow appears. Prefer one focused skill over a broad vague skill. Add examples when the desired behavior is easy to misunderstand.
