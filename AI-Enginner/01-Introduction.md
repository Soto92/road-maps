# Introduction to AI Engineering

## What is an AI Engineer?

An AI Engineer is a software engineer who builds applications on top of foundation models such as Claude, GPT, Gemini, Llama, and others. Rather than training models from scratch, they integrate pre-trained models with data, tools, prompts, context, evaluation, and production infrastructure to solve practical problems.

The role sits at the intersection of software engineering, product thinking, and applied machine learning. It is less about inventing new model architectures and more about making existing models reliable, useful, and affordable in real products.

> "In a nutshell, an AI engineer is a software engineer who specialises in the use and integration of foundational GenAI models such as Claude, GPT, BERT, and others. They don't 'build' these models, but rather use them to serve a certain purpose.
>
> On the other hand, a machine learning engineer is someone who actually develops models from scratch or using basic libraries and builds full end-to-end systems around them."
>
> — [Machine Learning vs AI Engineer: What Are the Differences?](https://towardsdatascience.com/machine-learning-vs-ai-engineer-no-confusing-jargon/?utm_source=roadmap&utm_medium=Referral&utm_campaign=TDS+roadmap+integration)

## Roles and Responsibilities

- **Problem framing:** identify where AI adds value and define success criteria.
- **Model selection:** choose models and providers based on capability, cost, latency, privacy, and lock-in.
- **Prompt and context engineering:** design instructions, context, tools, and memory.
- **Retrieval and data pipelines:** build RAG systems, embeddings, and data ingestion.
- **Agent design:** define tools, permissions, guardrails, and multi-step workflows.
- **Evaluation:** build datasets, metrics, and regression tests for non-deterministic systems.
- **Observability:** trace requests, monitor quality, cost, latency, and failures.
- **Safety and governance:** handle prompt injection, privacy, bias, and content policy.
- **Deployment and operations:** serve models, manage rate limits, caching, and fallbacks.
- **Collaboration:** work with product, design, data, security, and platform teams.

## Impact on Product Development

AI changes how products are built and what can be built:

- **Faster prototyping:** natural-language interfaces and model APIs shorten the path from idea to demo.
- **New interaction patterns:** chat, summarization, generation, agents, and multimodal experiences.
- **Non-deterministic behavior:** the same input can produce different outputs, so testing and UX must handle variability.
- **Evaluation-driven development:** quality is measured with datasets, rubrics, and human review rather than unit tests alone.
- **Data as a moat:** proprietary context, feedback loops, and workflows often matter more than the base model.
- **Cost and latency constraints:** token usage, model choice, caching, and streaming directly affect product viability.
- **Safety as a product requirement:** guardrails, disclosure, and abuse prevention are part of the experience.

## AI Engineer vs ML Engineer

| Dimension | AI Engineer | ML Engineer |
| --- | --- | --- |
| Primary focus | Applying and integrating pre-trained models | Building, training, and tuning models |
| Core skills | Software engineering, prompting, RAG, agents, evaluation, ops | ML theory, data pipelines, training, feature engineering, MLOps |
| Typical output | AI-powered product features and systems | Models, training pipelines, and model services |
| Data work | Curation, retrieval, context, feedback loops | Dataset construction, labeling, feature stores |
| Success metric | Product quality, reliability, cost, user impact | Model accuracy, generalization, training efficiency |
| Common tools | LLM APIs, vector DBs, orchestration frameworks, evals | PyTorch, TensorFlow, distributed training, experiment tracking |

The roles overlap: both need strong engineering and data skills, and both care about evaluation and production reliability. The distinction is primarily where the work sits in the stack.

## Tradeoffs

| Decision | Benefit | Cost |
| --- | --- | --- |
| Use foundation models | Fast time-to-market, strong capability | Cost, latency, provider dependency |
| Fine-tune a model | Specialized behavior, smaller prompts | Data, training cost, maintenance |
| Build RAG | Fresh, private knowledge without retraining | Retrieval quality and pipeline complexity |
| Use agents | Automation of multi-step tasks | Reliability, safety, and debugging complexity |
| Add guardrails | Safer, more predictable outputs | Extra latency and false positives |

## Use Cases

- Conversational assistants and copilots.
- Document Q&A and enterprise search.
- Summarization, extraction, and classification.
- Content generation and editing.
- Workflow automation with tools and agents.
- Multimodal applications involving audio, images, and video.

## Best Practices

- Start with the simplest approach that could work; add complexity only when evaluation justifies it.
- Define quality metrics and a representative evaluation set before optimizing.
- Treat prompts, context, and model versions as code.
- Instrument cost, latency, and quality from the first prototype.
- Design for failure: timeouts, retries, fallbacks, and human review.
- Keep sensitive data out of prompts unless the provider and policy allow it.

## Related Topics

- [Working With LLMs](02-WorkingWithLLMs.md)
- [AI Models](04-AIModels.md)
- [Evaluation and Observability](09-EvaluationAndObservability.md)
