# RAGs (Retrieval-Augmented Generation)

## Overview

Retrieval-Augmented Generation (RAG) grounds model answers in external data. Instead of relying only on what the model learned during training, the system retrieves relevant documents and includes them in the prompt. This improves accuracy, freshness, and traceability while reducing hallucinations.

## What are RAGs?

A RAG pipeline has two phases:

1. **Indexing (offline):** ingest documents, split them into chunks, embed the chunks, and store them in a vector database.
2. **Retrieval and generation (online):** embed the user's query, retrieve relevant chunks, and pass them to the model with instructions to answer using that context.

RAG is not a substitute for reasoning; it supplies knowledge. The model still needs to interpret, synthesize, and cite the retrieved material.

## Use Cases

- Enterprise Q&A over internal documents.
- Customer support grounded in help-center content.
- Legal, medical, and financial research with citations.
- Codebase and documentation assistants.
- Product search and recommendations.
- Personal assistants with access to notes and files.

## RAG vs Fine-Tuning

| Aspect | RAG | Fine-tuning |
| --- | --- | --- |
| Knowledge updates | Update the index; no retraining | Retrain or re-tune |
| Cost | Retrieval and token cost | Training and hosting cost |
| Transparency | Can cite sources | Behavior is baked into weights |
| Best for | Fresh, private, factual knowledge | Style, format, and specialized behavior |
| Risk | Retrieval quality and context noise | Overfitting and catastrophic forgetting |

They are complementary: fine-tune behavior, retrieve knowledge.

## Implementation Steps

### 1. Chunking

Split documents into meaningful units. Consider size, overlap, headings, tables, and metadata. Chunking quality strongly affects retrieval quality.

### 2. Embedding

Convert chunks into vectors with an embedding model. Keep the same model for indexing and queries.

### 3. Vector Database

Store vectors and metadata. Support filtering by tenant, date, source, or permissions.

### 4. Retrieval Process

Embed the query, retrieve top-k candidates, optionally filter, and rerank. Consider query rewriting, hybrid search, and multi-query retrieval.

### 5. Generation

Build a prompt with instructions, retrieved context, and the user question. Require citations, handle insufficient context, and constrain the answer format.

## Improving RAG Quality

- **Hybrid search:** combine vector similarity with keyword/BM25 search.
- **Reranking:** use a cross-encoder to reorder candidates.
- **Query rewriting:** expand, decompose, or clarify ambiguous queries.
- **Context compression:** remove irrelevant passages before generation.
- **Metadata filtering:** restrict retrieval by permissions, recency, or source.
- **Citations:** return source references for verification.
- **Fallbacks:** say "I don't know" when retrieval is weak.

## Ways to Implement

- **SDKs directly:** maximum control, more plumbing.
- **LangChain:** broad ecosystem and integrations.
- **RAGFlow:** end-to-end RAG platform with document parsing.
- **LlamaIndex:** data framework focused on retrieval and indexing.
- **Haystack:** pipeline-oriented framework for search and RAG.

## Tradeoffs

| Choice | Benefit | Cost |
| --- | --- | --- |
| More retrieved chunks | Better recall | More tokens, noise, and latency |
| Larger chunks | More context per chunk | Less precise retrieval |
| Smaller chunks | Precise matching | Fragmented context |
| Reranking | Better relevance | Extra latency and cost |
| Complex pipelines | Higher quality | More moving parts to debug |

## Best Practices

- Evaluate retrieval and generation separately.
- Build a labeled question-answer set for regression testing.
- Preserve source metadata and permissions.
- Handle "no relevant context" gracefully.
- Monitor retrieval latency, hit rate, and answer quality.
- Keep the index fresh and re-embed when models change.
- Log retrieved documents for debugging and audits.

## Common Pitfalls

- Chunking without regard to document structure.
- Retrieving too much context and burying the answer.
- Ignoring access control during retrieval.
- Assuming the model will ignore irrelevant or conflicting passages.
- Shipping without an evaluation set.

## Related Topics

- [Embeddings and Vector Databases](05-EmbeddingsAndVectorDatabases.md)
- [Context Engineering](03-ContextEngineering.md)
- [Evaluation and Observability](09-EvaluationAndObservability.md)
