# Context Engineering

## Overview

Context engineering is the discipline of building the right information environment for a model. Prompts tell the model what to do; context gives it what it needs to know. Good context engineering improves accuracy, reduces hallucinations, lowers cost, and makes behavior more predictable.

## Fundamentals

### Context vs Prompt Engineering

- **Prompt engineering** shapes the instruction: role, task, constraints, examples, and output format.
- **Context engineering** shapes everything else the model sees: retrieved documents, memory, tool results, conversation history, metadata, and permissions.

Prompt engineering is a subset of context engineering. A perfect instruction cannot compensate for missing or noisy context.

### What is a Context Layer?

A context layer is the system that assembles, filters, and delivers context to the model. It may include:

- Retrieval from documents, databases, and APIs.
- User and session memory.
- Tool outputs and environment state.
- Policies, permissions, and tenant isolation.
- Formatting, ranking, and compression.

### Context Sources

- **Static:** system prompts, policies, schemas, and reference documents.
- **Dynamic:** user input, conversation history, retrieved passages, tool results, and live data.
- **Derived:** summaries, embeddings, classifications, and cached facts.

### MCP (Model Context Protocol)

MCP standardizes how applications expose tools, resources, and prompts to models. It separates the model from the integration layer, making context sources reusable across clients and agents.

### Context Security

- Enforce access control before retrieval, not after generation.
- Prevent prompt injection from untrusted documents or tool outputs.
- Redact secrets and personal data.
- Isolate tenants and sessions.
- Log and audit context access.

### Context Evaluation

Measure whether the context is relevant, sufficient, fresh, and correctly prioritized. Evaluate retrieval quality separately from generation quality.

## Techniques

### State and Historical Context

Maintain conversation state, user preferences, and task progress. Summarize long histories and keep only what matters for the current step.

### Long-Context Processing

Use chunking, hierarchical summaries, and selective retrieval to handle inputs beyond the context window. Do not assume that a larger window eliminates the need for relevance filtering.

### Memory Systems

- **Short-term memory:** current conversation and task state.
- **Long-term memory:** durable facts, preferences, and past outcomes.
- **Episodic memory:** specific interactions and events.
- **Semantic memory:** generalized knowledge and entities.

Memory requires write policies, retrieval policies, and forgetting/expiry rules.

### Multi-Agent Context Sharing

Agents can share context through messages, shared memory, or a blackboard. Sharing improves coordination but risks contamination, duplication, and context bloat. Define what each agent is allowed to see.

### Context Failure Modes

- **Missing context:** the model guesses or hallucinates.
- **Stale context:** outdated facts produce wrong answers.
- **Irrelevant context:** noise distracts the model.
- **Context overflow:** important information is truncated.
- **Contradictory context:** conflicting sources confuse the model.
- **Injected context:** malicious content hijacks instructions.

## Tools and Context Warehouses

- **Modus:** context and data integration for AI systems.
- **DataHub:** metadata catalog and lineage.
- **Atlan:** data catalog and governance.
- **PostHog:** product analytics and event context.

The exact tool matters less than the principles: discover sources, govern access, track lineage, and serve the right context at the right time.

## Tradeoffs

| Choice | Benefit | Cost |
| --- | --- | --- |
| More context | Better coverage | Higher cost, latency, and noise |
| Aggressive filtering | Focused, cheaper prompts | Risk of missing critical information |
| Persistent memory | Personalization and continuity | Privacy, staleness, and storage complexity |
| Multi-agent sharing | Coordination | Contamination and debugging difficulty |

## Use Cases

- Enterprise Q&A over private documents.
- Personalized assistants with memory.
- Agents that call tools and APIs.
- Multi-tenant SaaS with strict data isolation.
- Long-running workflows that span sessions.

## Best Practices

- Retrieve before you generate; ground answers in sources.
- Rank and compress context instead of dumping everything.
- Separate trusted instructions from untrusted content.
- Include provenance and timestamps where freshness matters.
- Evaluate retrieval and generation independently.
- Design memory with explicit write, read, and expiry policies.

## Related Topics

- [Working With LLMs](02-WorkingWithLLMs.md)
- [RAGs](06-RAGs.md)
- [AI Agents](07-AIAgents.md)
