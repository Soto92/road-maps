# Product Requirements

## Overview

Product requirements communicate what to build, why it matters, and how success will be measured. They align design, engineering, and stakeholders and reduce ambiguity before and during delivery.

## PRDs (Product Requirements Documents)

A PRD documents the what, why, and success criteria for a feature.

### Typical Sections

- **Problem and context:** who has the problem and why it matters.
- **Goals and non-goals:** what success looks like and what is out of scope.
- **Users and use cases:** primary scenarios and edge cases.
- **Requirements:** functional and non-functional.
- **Success metrics:** how impact will be measured.
- **Risks and dependencies:** open questions and constraints.
- **Launch considerations:** rollout, support, and documentation.

**Tradeoffs:** a detailed PRD aligns teams but can become bloated and slow; a lightweight PRD is fast but may leave gaps.

## User Stories

Short descriptions of functionality from a user's perspective.

### Format

> As a [user], I want [capability] so that [benefit].

### Good Stories

- Focus on user value.
- Are small enough to deliver.
- Include clear acceptance criteria.
- Avoid prescribing implementation.

**Tradeoffs:** user stories keep focus on value but can oversimplify complex workflows.

## Job Stories

Context-driven alternatives to user stories, focused on situations and motivations.

### Format

> When [situation], I want to [motivation], so I can [expected outcome].

Job stories emphasize context and causality, which can reveal needs that role-based stories miss.

**Tradeoffs:** job stories capture motivation well but can be harder to map to delivery tasks.

## Agent Specs

Specifications for AI agents, including their goals, tools, and boundaries.

### Key Elements

- **Goal:** what the agent is trying to accomplish.
- **Tools:** APIs, data sources, and actions available.
- **Permissions:** what the agent may and may not do.
- **Context:** information the agent receives.
- **Guardrails:** validation, limits, and escalation paths.
- **Success and failure criteria:** how to evaluate behavior.
- **Human-in-the-loop:** when approval is required.

**Tradeoffs:** detailed specs improve safety and testability but can constrain flexibility; agents also need evaluation and monitoring beyond static requirements.

## Tradeoffs

| Artifact | Best For | Limitation |
| --- | --- | --- |
| PRD | Alignment and scope | Can become heavyweight |
| User story | Incremental delivery | May miss context |
| Job story | Motivation and situations | Harder to estimate |
| Agent spec | Safety and behavior | Needs ongoing evaluation |

## Use Cases

- Defining a new feature or product.
- Aligning cross-functional teams.
- Handing work to engineering and design.
- Documenting decisions and scope.
- Specifying AI agent behavior and limits.

## Best Practices

- Start with the problem and outcome.
- Keep requirements testable.
- Separate must-haves from nice-to-haves.
- Include non-functional requirements.
- Link requirements to metrics.
- Update the document as decisions change.
- Prefer collaboration over handoff.

## Common Pitfalls

- Writing requirements as solutions.
- Omitting success criteria.
- Ignoring edge cases and failure states.
- Over-specifying implementation details.
- Letting the document go stale.

## Related Topics

- [Prioritization and Roadmapping](14-PrioritizationAndRoadmapping.md)
- [Working with Engineers](22-WorkingWithEngineers.md)
- [Designing AI Features](20-DesigningAIFeatures.md)
