# Architecture

## Request lifecycle

1. **Embed query** with a local bge-small model (one vector, reused by the cache, dense retrieval and compression).
2. **Semantic cache lookup** (experiment 06+). Cosine similarity against previously answered queries; at or above τ the cached answer, context and metadata are returned and *no* retrieval or API call happens.
3. **Retrieve.** Dense top-k via a matrix product over normalized embeddings. In hybrid mode, BM25 runs in parallel and the two ranked lists are merged with reciprocal rank fusion (`1/(60+rank)`), which avoids having to normalize incomparable score scales.
4. **Rerank** (04+). A cross-encoder scores `(query, passage)` jointly over the candidate pool and keeps the top-k.
5. **Compress** (05+). Retrieved chunks are split into sentences; sentences are embedded and greedily selected by similarity to the query until a token budget is filled, then restored to original order within each chunk. Selection quality is measured directly by *context hit*.
6. **Route** (07). A deterministic complexity heuristic (question length, comparison/calculation markers, multi-part phrasing) picks the cheap or strong model.
7. **Generate** with a system prompt that requires grounding in numbered passages, citation, brevity and an exact abstention string when the answer is absent.
8. **Record** token usage, billed cost, per-span latency, route, cache metadata and the exact context sent (so the judge scores faithfulness against what the model really saw).

## Data flow offline

`ingest` → `data/processed/*.json` (line-oriented text; tables become `a | b | c` rows) → `index` (chunks + embeddings, cached under `data/index/<chunking-key>/`; only chunker, size, overlap and embedding model affect the key, so experiments that share chunking share an index) → `run` → `results/<experiment>.json` → `report`.

## Why the experiment ordering matters

Lever order moves from *retrieval quality* (02–04) to *prompt size* (05) to *avoiding calls* (06) to *cheaper calls* (07). Retrieval fixes come first because compression and routing can only preserve quality if the right evidence is retrieved in the first place; otherwise the ablation would conflate "cheaper" with "worse retrieval".

## Failure modes the harness is designed to surface

| Failure | Where it shows up |
|---|---|
| Compression drops the one sentence that mattered | Context hit falls while Hit@k stays flat |
| Cache returns a near-neighbor's answer (e.g. year 2 vs year 3 charge) | False-hit rate |
| Router sends a hard question to the cheap tier | Per-route correctness gap |
| Faster pipeline hallucinates when evidence is thin | Faithfulness drop, abstain-rate change |
| Reranker improves quality but dominates latency | Per-span mean latency |
