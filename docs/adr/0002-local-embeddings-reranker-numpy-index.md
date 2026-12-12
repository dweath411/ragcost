# ADR-0002: Local embeddings and reranker, NumPy + BM25 index

## Context
The corpus is a few thousand chunks. Paid embedding calls would add cost and network latency to every query and every index rebuild, and would blur the cost of the *generation* step being optimized.

## Decision
- Embeddings: `BAAI/bge-small-en-v1.5` run locally. Reranker: `cross-encoder/ms-marco-MiniLM-L-6-v2` run locally.
- Index: normalized embedding matrix in memory (`emb @ q`) plus `rank-bm25`, persisted as `.npy` + JSONL, keyed by the chunking configuration.

## Consequences
- (+) Retrieval and reranking cost $0 in API spend; billed cost isolates generation.
- (+) Exact search over a few thousand vectors is milliseconds; an ANN index would add complexity with no measurable benefit at this scale.
- (−) Local CPU latency is machine-dependent, so it is reported as per-span means.
- (−) Does not demonstrate operating a vector database. At >10⁶ chunks the index layer should move to pgvector/Qdrant behind the same `Index` interface.
