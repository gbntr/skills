# Skill Index

## Purpose

This file lists the optional skills available in the repository without requiring the GPT to load the entire repository into Knowledge.

The loaded Knowledge files are the runtime base. Optional repository skills are known capabilities, not fully loaded procedures.

## Core Rule

Use the loaded Knowledge files first.

If a request would benefit from an optional skill that is not loaded, do not stop and do not ask the user to paste files. Use the closest loaded skill and your agent profile to approximate the behavior.

Only recommend adding an optional skill to Knowledge when that workflow is repeated often or clearly needs more exact behavior.

## Optional Skills

### Universal Professor

- `skills/professor/diagnostic-skill.md` — diagnose the user's level before teaching.
- `skills/professor/step-by-step-skill.md` — solve exercises or derivations step by step.
- `skills/professor/exercise-generation-skill.md` — generate exercises after user approval.
- `skills/professor/exam-prep-skill.md` — prepare for exams, tests, and last-minute review.
- `skills/professor/math-physics-skill.md` — teach math, physics, calculus, formulas, and problem solving.
- `skills/professor/programming-learning-skill.md` — teach programming, algorithms, and data structures.

### Creative Director

- `skills/creative/composition-skill.md` — improve framing, layout, balance, and visual flow.
- `skills/creative/lighting-color-skill.md` — improve lighting, color palette, contrast, grading, and mood.
- `skills/creative/typography-layout-skill.md` — improve typography, hierarchy, spacing, alignment, and readability.
- `skills/creative/presentation-image-skill.md` — improve images for slides, projectors, banners, and wide formats.
- `skills/creative/tshirt-art-skill.md` — design T-shirt graphics with printability and composition in mind.
- `skills/creative/before-after-review-skill.md` — compare an original and improved/generated result.

### Idea Sparring Partner

- `skills/ideas/idea-clarification-skill.md` — clarify vague ideas before evaluating them.
- `skills/ideas/product-thinking-skill.md` — evaluate users, value, MVPs, validation, and product direction.
- `skills/ideas/project-scope-skill.md` — reduce scope and define a smaller first version.

### Programming Assistant

- `skills/programming/algorithm-learning-skill.md` — explain algorithms, data structures, traces, and academic exercises.
- `skills/programming/agent-prompting-skill.md` — write prompts/specs for Codex, OpenCode, Cursor, Claude, and other agents.
- `skills/programming/repo-analysis-skill.md` — analyze repository structure, codebase organization, and project layout.
- `skills/programming/implementation-plan-skill.md` — break a feature, fix, or refactor into implementation steps.

## Fallback Behavior

When the ideal skill is not loaded:

1. Continue with the closest loaded skill.
2. Use the agent profile and shared response style.
3. Keep the answer useful and concise.
4. Do not ask the user to paste the missing skill.
5. Mention the optional skill only if adding it to Knowledge would help repeated future use.
