# Working With LLMs

## Overview

Large Language Models (LLMs) are neural networks trained to predict the next token in a sequence. At sufficient scale, this objective produces models that can follow instructions, reason over context, write code, and use tools. Working with LLMs means understanding their capabilities, limits, and the levers that shape their output.

## How LLMs Work

- **Pretraining:** the model learns statistical patterns from large text corpora by predicting the next token.
- **Post-training:** instruction tuning and preference optimization align the model with human instructions and safety expectations.
- **Inference:** the model generates text one token at a time, conditioning on the prompt and previously generated tokens.
- **Embeddings:** internal vector representations used for retrieval, clustering, and similarity.
- **Fine-tuning:** further training on domain data to specialize behavior.

## Common Terminology

- **AI vs AGI:** narrow AI solves specific tasks; AGI would match or exceed human capability across domains.
- **LLM:** a large model trained on text (and increasingly multimodal data).
- **Embedding:** a dense vector representing meaning, used for search and similarity.
- **Training:** the process of adjusting model weights from data.
- **Inference:** running a trained model to produce outputs.
- **AI agent:** a system that plans, calls tools, and takes actions toward a goal.
- **Vector database:** storage and indexing for embeddings and similarity search.
- **RAG:** retrieval-augmented generation; grounding responses in retrieved data.
- **Fine-tuning:** adapting a model to a domain or task with additional training.
- **Prompt engineering:** designing instructions and examples to elicit desired behavior.
- **Context engineering:** designing the entire information environment the model sees.
- **Inference engineering:** optimizing serving, batching, caching, and latency.
- **Harness engineering:** building the surrounding system—tools, loops, guardrails, evaluation—that makes a model reliable.

## Context Window

The context window is the maximum number of tokens the model can consider at once, including the system prompt, conversation history, retrieved documents, and output.

- **Larger windows** allow more context but increase cost and latency and can dilute attention.
- **"Lost in the middle"** describes degraded recall for information buried in long contexts.
- **Token budget** should be managed deliberately: prioritize instructions, recent turns, and high-value retrieved content.

## Core Elements

- **Tokens:** the units of text the model processes. Token counts drive cost and context limits.
- **Context:** everything provided to the model in a single request.
- **Sampling parameters:**
  - **Temperature:** randomness; lower is more deterministic.
  - **Top-K:** limits sampling to the K most likely tokens.
  - **Top-P (nucleus sampling):** limits sampling to a cumulative probability mass.
  - **Repetition penalties:** discourage repeated tokens.

## Prompt Engineering Techniques

- **Zero-shot:** instructions without examples.
- **Few-shot:** a small number of examples to demonstrate the pattern.
- **Chain-of-Thought (CoT):** encourage step-by-step reasoning.
- **ReAct:** interleave reasoning with tool calls and observations.
- **Input formatting:** delimiters, schemas, and structured sections.
- **Function calling:** let the model request structured tool invocations.
- **Prompt caching:** reuse stable prefixes to reduce cost and latency.
- **Streaming responses:** improve perceived latency.
- **System prompting:** define role, constraints, context, and structured output requirements.

## Prompt vs Context Engineering

Prompt engineering focuses on the instruction. Context engineering focuses on the whole information environment:

- **External memory:** persistent notes, user preferences, and past interactions.
- **RAG and dynamic filters:** retrieve only relevant, permitted information.
- **Context compaction:** summarize or prune history to fit the window.
- **Context isolation:** keep separate tasks, tenants, or agents from contaminating each other.

## Tradeoffs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Larger context | More information available | Higher cost, latency, and distraction |
| More few-shot examples | Better format adherence | Longer prompts and token cost |
| Higher temperature | More creativity and diversity | Less consistency and reliability |
| Chain-of-thought | Better complex reasoning | More tokens and latency |
| Fine-tuning | Specialized behavior | Data, cost, and maintenance |

## Use Cases

- Chat assistants and copilots.
- Summarization, extraction, and classification.
- Code generation and review.
- Structured data extraction from documents.
- Retrieval-grounded Q&A.
- Agentic workflows with tools.

## Best Practices

- Be explicit about role, task, constraints, and output format.
- Provide examples when format or style matters.
- Use structured outputs and schemas for machine-consumed results.
- Keep prompts versioned and test changes against an evaluation set.
- Measure token usage, latency, and cost per request.
- Prefer retrieval and context engineering over stuffing everything into the prompt.

## Related Topics

- [Context Engineering](03-ContextEngineering.md)
- [AI Models](04-AIModels.md)
- [RAGs](06-RAGs.md)
