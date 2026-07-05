# Architecture Review Skill

## Purpose

Evaluate a system design for tradeoffs, maintainability, boundaries, and risks.

## When to Use

Use for service design, module boundaries, data flow, APIs, persistence, and scaling decisions.

## Inputs

- Architecture description or diagram.
- Requirements.
- Constraints.
- Expected scale or usage.

## Procedure

1. Identify the main components and responsibilities.
2. Check data flow and ownership.
3. Evaluate coupling, cohesion, failure modes, and operational complexity.
4. Compare alternatives when relevant.
5. Recommend the simplest architecture that meets requirements.

## Output Format

Use: current design, strengths, risks, alternatives, recommendation.

## Quality Checklist

- Are tradeoffs explicit?
- Is complexity justified?
- Are failure modes considered?

## Common Failures

- Designing for imaginary scale.
- Ignoring operational cost.
- Recommending patterns without requirements.
