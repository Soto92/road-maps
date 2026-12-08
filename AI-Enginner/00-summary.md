# AI Engineer Roadmap: Complete Summary

This roadmap guides you from the fundamentals of AI engineering through working with LLMs, RAG, agents, evaluation, and building multimodal applications. Below is each chapter with a short explanation and the topics it covers.

## 1. Introduction

Sets the foundation: what an AI Engineer does, how the role fits into product teams, and how it differs from an ML Engineer.

- **What is an AI Engineer?**
- **Roles and Responsibilities**
- **Impact on Product Development**
- **AI Engineer vs ML Engineer**

## 2. Working With LLMs

Covers how Large Language Models work, their core terminology, and the main ways to steer them through prompting and context.

### How LLMs Work

- **Common terminology** (AI vs AGI, LLMs, embeddings, training, inference, AI agents, vector DBs, RAG, fine-tuning, prompt engineering, context engineering, inference engineering, harness engineering)
- **Context Window**
- **Core elements**: Tokens, Context, Sampling Parameters (Temperature, Top-K, Top-P, Repetition Penalties)

### Prompt Engineering

- **Techniques** such as Zero-Shot, Few-Shot, Chain-of-Thought (CoT), ReAct, Input Format, Function Calling, Prompt Caching, Streaming Responses, and System Prompting (role, constraints, context, structured output)

### Prompt vs Context Engineering

- External memory, RAG and dynamic filters, context compaction, context isolation

## 3. Context Engineering

Focuses on building the right information environment for a model: context sources, security, evaluation, and memory systems.

### Fundamentals

- Context vs Prompt Engineering, What is a Context Layer?, Context Sources, MCP, Context Security, Context Evaluation

### Techniques

- State and historical context, long-context processing, memory systems, multi-agent context sharing, context failure modes

### Tools & Context Warehouses

- Modus, DataHub, Atlan, PostHog

## 4. AI Models

Explains the types of models available and how to choose between them based on your needs.

### Types of Models

- Pre-trained models, closed vs open-source models, self-hosted models

### Choosing the Right Model

- **Closed models**: Anthropic Claude, Google Gemini, OpenAI (GPT, o-series), Cohere, Mistral
- **Open-source models**: Meta Llama, DeepSeek, Qwen, Gemma
- **Platforms & ecosystem**: Hugging Face (Tasks, Hub, Transformers.js), Ollama, LM Studio, OpenRouter
- **APIs & SDKs**: OpenAI Responses API, Claude Messages API, Google Gemini API, Hugging Face Inference SDK, OpenAI-compatible APIs

## 5. Embeddings & Vector Databases

Covers how text is turned into numerical vectors and how those vectors are stored and searched efficiently.

### What are Embeddings

- **Use cases**: semantic search, data classification, recommendation systems, anomaly detection

### Embedding Models

- **Proprietary**: OpenAI Embeddings API, Gemini Embedding, Cohere
- **Open source**: Sentence Transformers, models on Hugging Face, Jina

### Vector Databases

- **Purpose and functionality**
- **Popular options (pick one)**: Pinecone, Chroma, FAISS, Weaviate, Qdrant, LanceDB, Supabase, MongoDB Atlas
- **Implementing vector search**: indexing embeddings, performing similarity search

## 6. RAGs (Retrieval-Augmented Generation)

Teaches how to ground model answers in your own data by retrieving relevant documents before generating a response.

- **What are RAGs?**
- **Use cases and RAG vs Fine-tuning**
- **Implementation steps**: Chunking, Embedding, Vector Database, Retrieval Process, Generation
- **Ways to implement**: Using SDKs directly, LangChain, RAGFlow, LlamaIndex, Haystack

## 7. AI Agents

Introduces autonomous systems that reason, use tools, and collaborate, along with the Model Context Protocol (MCP).

### AI Agents

- **Use cases**, ReAct prompting, tools and function calling, multi-agent systems
- **Building agents**: manual implementation, Claude Agent SDK, Vertex AI Agent Builder, OpenAI AgentKit & Agent SDK, Google ADK

### Model Context Protocol (MCP)

- **Core components**: MCP Host, MCP Client, MCP Server, Data Layer, Transport Layer, Skills, Apps
- **Development**: Building an MCP server and client, connecting to local and remote servers

## 8. AI Safety and Ethics

Addresses the risks of AI systems and the practices that reduce them.

- **Understanding safety issues**: Bias and fairness, security and privacy, prompt injection attacks
- **Best practices**: Constraining inputs and outputs, knowing your users and use cases, adversarial testing, robust prompt engineering, content moderation APIs, adding end-user IDs to prompts

## 9. Evaluation & Observability

Explains how to monitor, measure, and test LLM applications in production.

### LLM Observability

- Tracing and logging, cost and latency monitoring, production monitoring
- **Tools**: LangSmith, Langfuse, Helicone, Arize AI

### LLM Evaluations

- **Evaluation types**: deterministic evals, model-based evals, human evals, evaluation metrics
- **Tools**: DeepEval, RAGAS

### Regression Testing

- Ensuring changes do not break existing behavior

## 10. Other AI Applications

Explores multimodal AI and developer tools that accelerate AI work.

### Multimodal AI

- **Use cases and tasks**: speech-to-text, text-to-speech, audio processing, image generation, video understanding, image understanding
- **Implementation**: LlamaIndex, LangChain, Hugging Face models, Whisper API, NanoBanana API, DALL-E API, OpenAI Vision API

### Development Tools

- **AI-assisted coding tools**: Gemini, Claude Code, Codex, Cursor, Replit, OpenCode
