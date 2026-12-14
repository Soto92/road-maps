# Embeddings and Vector Databases

## Overview

Embeddings turn text, images, and other data into dense numerical vectors that capture meaning. Similar items have nearby vectors, enabling semantic search, clustering, recommendation, and retrieval for RAG. Vector databases store and index these vectors so similarity search is fast at scale.

## What are Embeddings?

An embedding is a fixed-length vector produced by a model. Instead of matching keywords, embeddings let you compare meaning: "car" is closer to "automobile" than to "banana".

### Use Cases

- **Semantic search:** find documents by meaning rather than exact words.
- **Data classification:** cluster or label items by similarity.
- **Recommendation systems:** suggest related items, users, or content.
- **Anomaly detection:** flag items far from normal clusters.
- **Deduplication:** find near-duplicate records.
- **RAG retrieval:** fetch relevant context for an LLM.

## Embedding Models

### Proprietary

- **OpenAI Embeddings API:** widely used, strong general-purpose embeddings.
- **Gemini Embedding:** Google's embedding models with multimodal options.
- **Cohere:** embeddings tuned for search and enterprise use.

### Open Source

- **Sentence Transformers:** popular library with many pretrained models.
- **Hugging Face models:** a large catalog of embedding models.
- **Jina:** embedding models optimized for retrieval and multilingual use.

### Choosing an Embedding Model

Consider:

- **Quality on your domain:** evaluate retrieval, not just benchmarks.
- **Dimensions:** larger vectors cost more storage and memory.
- **Language and modality:** multilingual or multimodal support.
- **Latency and cost:** hosted vs local inference.
- **Max input length:** how much text fits in one embedding.

## Vector Databases

### Purpose and Functionality

A vector database stores embeddings with metadata and supports approximate nearest-neighbor (ANN) search. Core features:

- **Indexing:** HNSW, IVF, PQ, and other ANN structures.
- **Similarity metrics:** cosine, dot product, Euclidean distance.
- **Metadata filtering:** combine vector similarity with structured filters.
- **CRUD and updates:** add, update, and delete vectors.
- **Scalability:** sharding, replication, and persistence.

### Popular Options

- **Pinecone:** managed vector database.
- **Chroma:** lightweight, developer-friendly.
- **FAISS:** library for efficient similarity search (not a full database).
- **Weaviate:** vector database with hybrid search.
- **Qdrant:** open-source vector database with filtering.
- **LanceDB:** embedded vector database for local and serverless use.
- **Supabase:** Postgres-based platform with vector support.
- **MongoDB Atlas:** vector search in a document database.

### Implementing Vector Search

1. **Chunk** source content into meaningful units.
2. **Embed** each chunk with a consistent model.
3. **Index** vectors with metadata.
4. **Query** by embedding the user's question.
5. **Retrieve** top-k neighbors, optionally filtered.
6. **Rerank** results with a cross-encoder or rules.
7. **Evaluate** relevance and answer quality.

## Tradeoffs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Larger embeddings | More expressive | Storage, memory, and latency |
| Approximate ANN | Fast at scale | Small recall loss |
| Exact search | Best recall | Slow on large datasets |
| Managed vector DB | Less operations | Cost and lock-in |
| Embedded/local DB | Simple and cheap | Limited scale and features |
| Hybrid search | Better relevance | More complexity and tuning |

## Use Cases

- Enterprise document search and Q&A.
- Product and content recommendations.
- Duplicate and near-duplicate detection.
- Clustering and topic discovery.
- Multimodal search across text and images.
- Retrieval for RAG pipelines.

## Best Practices

- Use the same embedding model for indexing and querying.
- Chunk with overlap and preserve metadata for filtering.
- Store source references alongside vectors.
- Evaluate recall and relevance with a labeled set.
- Re-embed when you change models or chunking strategy.
- Combine vector search with keyword/BM25 for hybrid retrieval.
- Monitor index size, latency, and freshness.

## Related Topics

- [RAGs](06-RAGs.md)
- [Context Engineering](03-ContextEngineering.md)
- [AI Models](04-AIModels.md)
