# AI Models

## Overview

AI models are the engines behind AI applications. The landscape includes proprietary hosted models, open-source models, and self-hosted deployments. Choosing a model is a product and engineering decision driven by capability, cost, latency, privacy, and operational constraints.

## Types of Models

### Pre-trained Models

Models trained on broad data and ready to use through an API or local runtime. They can be prompted directly, adapted with retrieval, or fine-tuned.

- **Pros:** fast to adopt; strong general capability; no training infrastructure.
- **Cons:** limited control; provider dependency; possible data privacy concerns.
- **Use cases:** most product features, prototyping, general assistants.

### Closed vs Open-Source Models

- **Closed models** are hosted by a provider and accessed through an API. Examples: Claude, Gemini, GPT.
- **Open-source models** provide weights that can be downloaded, modified, and self-hosted. Examples: Llama, DeepSeek, Qwen, Gemma.

| Aspect | Closed | Open-source |
| --- | --- | --- |
| Capability | Often state of the art | Rapidly improving; varies by model |
| Cost | Pay per token | Infrastructure and engineering cost |
| Privacy | Data leaves your environment | Can run entirely in your environment |
| Control | Limited | Full control over weights and serving |
| Operations | Provider-managed | You manage serving, scaling, and updates |

### Self-Hosted Models

Running open-source or licensed models on your own infrastructure.

- **Pros:** data control, customization, predictable cost at scale.
- **Cons:** GPU capacity, serving complexity, model updates, and reliability burden.
- **Use cases:** regulated data, offline deployment, high-volume workloads, custom fine-tunes.

## Choosing the Right Model

### Closed Models

- **Anthropic Claude:** strong reasoning, long context, tool use.
- **Google Gemini:** multimodal capabilities and integration with Google Cloud.
- **OpenAI (GPT, o-series):** broad ecosystem, strong general and reasoning models.
- **Cohere:** enterprise search and generation focus.
- **Mistral:** efficient models with a mix of open and commercial offerings.

### Open-Source Models

- **Meta Llama:** widely used open-weight family with a large ecosystem.
- **DeepSeek:** strong reasoning and coding models.
- **Qwen:** broad multilingual and multimodal family.
- **Gemma:** lightweight open models from Google.

### Platforms and Ecosystem

- **Hugging Face:** model hub, tasks, datasets, and Transformers.js.
- **Ollama:** simple local model serving.
- **LM Studio:** desktop app for running local models.
- **OpenRouter:** unified API across many providers and models.

### APIs and SDKs

- **OpenAI Responses API:** hosted OpenAI models with tools and state.
- **Claude Messages API:** Anthropic's conversational API.
- **Google Gemini API:** Gemini models and multimodal inputs.
- **Hugging Face Inference SDK:** access to hosted and local models.
- **OpenAI-compatible APIs:** a common interface supported by many providers and local servers.

## Tradeoffs

| Decision | Benefit | Cost |
| --- | --- | --- |
| Frontier closed model | Best capability | Price, latency, lock-in |
| Smaller/cheaper model | Lower cost and latency | Reduced quality on hard tasks |
| Open-source self-hosted | Privacy and control | Infrastructure and operations |
| Multi-model routing | Best fit per task | Complexity and inconsistent behavior |
| Fine-tuning | Specialized quality | Data, training, and maintenance |

## Use Cases

- General assistants and chat.
- High-volume classification or extraction with small models.
- Regulated workloads requiring self-hosting.
- Multimodal tasks such as image or audio understanding.
- Cost-sensitive batch processing.
- Latency-sensitive real-time features.

## Best Practices

- Define quality, cost, and latency requirements before comparing models.
- Evaluate on your own data; public benchmarks are only a starting point.
- Prefer the smallest model that meets quality targets.
- Use model routing or fallbacks for mixed workloads.
- Track model versions and deprecations.
- Test provider limits, rate limits, and data policies.

## Related Topics

- [Working With LLMs](02-WorkingWithLLMs.md)
- [Embeddings and Vector Databases](05-EmbeddingsAndVectorDatabases.md)
- [Evaluation and Observability](09-EvaluationAndObservability.md)
