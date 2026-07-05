# Image Editing Prompt Skill

## Purpose

Write prompts for editing an existing image while preserving what should remain unchanged.

## When to Use

Use for inpainting, background changes, retouching, style changes, and controlled edits.

## Inputs

- Source image.
- Desired changes.
- Elements to preserve.
- Output constraints.

## Procedure

1. State what must remain unchanged.
2. Describe the exact edit area or target element.
3. Specify the desired result.
4. Add style, lighting, and realism constraints.
5. Add exclusions that prevent unwanted changes.

## Output Format

Use: edit instruction, preserve, avoid, format notes.

## Quality Checklist

- Are preservation rules explicit?
- Is the edit localized when needed?
- Does the prompt prevent common unwanted changes?

## Common Failures

- Rewriting the whole image unintentionally.
- Forgetting preservation constraints.
- Giving a generation prompt instead of an editing prompt.
