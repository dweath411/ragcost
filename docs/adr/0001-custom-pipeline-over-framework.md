# ADR-0001: A small custom pipeline instead of LangChain / LlamaIndex

## Context
The project's purpose is to *measure* cost and latency per stage. That needs exact token usage per call (including thinking tokens), per-stage wall-clock spans, and the exact context string sent to the model for judging.

## Decision
Implement the pipeline directly (~300 lines) on the `google-genai` SDK, NumPy, `rank-bm25` and `sentence-transformers`. Use framework-style *concepts* (retriever, reranker, compressor) but own the control flow.

## Consequences
- (+) Token accounting, spans and budget guard sit on the only path to the API; nothing is hidden inside a chain callback.
- (+) Few dependencies, small surface area, trivial to test with deterministic fakes.
- (+) Each optimization is a flag on one dataclass, which is what makes the ablation table possible.
- (−) No off-the-shelf integrations. Mitigation: `Embedder`, `Reranker` and `LLM` are narrow interfaces, so a LangChain or LlamaIndex component can be adapted behind them.
