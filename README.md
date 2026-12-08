# ragcost - cost and latency-aware RAG with an automated evaluation harness

A retrieval-augmented QA system over public SEC variable-annuity prospectuses, built to answer one engineering question rigorously:

> **How much cost and latency can you remove from a RAG pipeline before answer quality moves - and how do you *know* it didn't?**

The repository is organized around that question. Seven pipeline configurations are evaluated on the same golden set. Each configuration changes exactly **one** lever on top of the previous one, so every delta in the results table is attributable. Quality is gated by an evaluation suite (retrieval metrics, LLM-judged correctness and faithfulness, cache false-hit rate), and cost and latency are measured per request from real token usage and wall-clock spans.

No chat-with-your-PDF demo: the corpus is long, table-heavy regulatory text where fee schedules, conditions and cross-references make naive chunking and naive context stuffing visibly fail.

## Results

<!-- RESULTS:START -->
_Not yet populated. Run `make all`, then `ragcost report --update-readme` fills this section from `results/*.json`._
<!-- RESULTS:END -->

![Cost, latency and quality by experiment](docs/assets/results.png)

Numbers are generated, never hand-edited. Cost is real billed tokens (including Gemini thinking tokens, which bill as output) priced from [`configs/pricing.yaml`](configs/pricing.yaml). Latency is end-to-end wall clock per query on the machine that ran the benchmark, measured sequentially after model warm-up. See [Threats to validity](#threats-to-validity).

## System design

```mermaid
flowchart LR
  Q[Query] --> E["Embed query<br/>bge-small (local)"]
  E --> C{"Semantic cache<br/>cosine ≥ τ"}
  C -- hit --> A[Cached answer]
  C -- miss --> R["Retrieve<br/>dense | hybrid BM25+dense (RRF)"]
  R --> RR["Cross-encoder rerank<br/>(local)"]
  RR --> CP["Extractive compression<br/>sentence-level, token budget"]
  CP --> RT{"Router<br/>complexity heuristic"}
  RT -- simple --> F["Gemini 3.5 Flash-Lite"]
  RT -- complex --> S["Gemini 3.5 Flash"]
  F --> O["Answer + per-span trace + token cost"]
  S --> O
```

Only the generation step is a paid API call. Embedding, BM25, reranking and compression all run locally, so optimizations that shrink the *prompt* trade local CPU latency for billed tokens, and the benchmark reports both sides of that trade.

### The seven experiments

Experiments are **cumulative** ([`configs/experiments.yaml`](configs/experiments.yaml)); each inherits the previous settings and changes one lever.

| # | Experiment | Lever | Hypothesis |
|---|---|---|---|
| 01 | `baseline` | Fixed 256-word windows, dense top-6, strong model | Reference point |
| 02 | `paragraph-chunking` | Chunk on paragraph / table-row boundaries | Fee tables and clauses stop being cut mid-row → higher evidence recall |
| 03 | `hybrid` | Dense + BM25 fused with reciprocal rank fusion | Exact terms (rider names, section numbers, percentages) are poorly served by embeddings alone |
| 04 | `rerank` | Cross-encoder over 20 fused candidates → top-6 | Better precision at the cut-off; costs local latency |
| 05 | `compress` | Retrieve 10, keep the most query-relevant sentences within 900 tokens | Fewer prompt tokens at equal evidence retention |
| 06 | `cache` | Semantic cache on query embeddings (τ = 0.92) | Near-duplicate questions cost $0 and skip retrieval; risk is false hits |
| 07 | `routing` | Heuristic router: Flash-Lite for simple lookups, Flash for complex questions | Most questions are single-fact lookups that a cheaper tier answers correctly |

## Evaluation methodology

Full detail in [`docs/EVAL_METHODOLOGY.md`](docs/EVAL_METHODOLOGY.md). In brief:

- **Golden set.** ~80 questions generated from passages sampled round-robin across documents, five question types (lookup, numeric, definition, conditional, multi-condition). Every item carries a **verbatim evidence span**, validated by string match against the source passage; items that fail are discarded. `ragcost review-eval` supports human verification, and `--verified-only` restricts runs to reviewed items.
- **Retrieval ground truth is the evidence span, not a chunk id** ([ADR-0003](docs/adr/0003-evidence-span-ground-truth.md)). A chunk is a hit when ≥60% of the span's word trigrams appear in it. That is what lets one golden set score every chunking strategy fairly. Metrics: Hit@k, MRR, and *context hit* (is the evidence still present after compression?).
- **Generation quality.** LLM-as-judge returns correctness (0 / 0.5 / 1 against the reference) and faithfulness (supported by the context actually sent to the model). Judge calls are cached on disk by content hash, so re-runs and identical answers across configurations are free.
- **Cache quality.** About a third of questions are re-asked as paraphrases after the originals. A hit is *correct* only when it returns the answer cached for the same source question; a hit on a different question is a false hit. The report shows paraphrase recall and false-hit rate side by side.
- **Routing quality.** Correctness is reported per route, so a cheaper tier that silently degrades answers shows up as a gap.
- **Regression gate.** `ragcost gate` exits non-zero if correctness or faithfulness fall below thresholds; the manual CI workflow runs a smoke eval and posts a metrics diff to the job summary.

## Observability and cost accounting

Every request produces a span breakdown (`embed_query`, `cache_lookup`, `retrieve`, `compress`, `generate`) and a token/cost record from the provider's own usage metadata (prompt, candidates and thinking tokens). Aggregates include p50/p95 latency and mean per-stage latency, which is how the local-versus-billed trade in experiments 04 and 05 is made visible. A hard budget guard (`--max-usd`) stops a run *before* the next call once the cap is reached; completed experiments are persisted and re-runs resume.

Tracing is a small in-process module with plain-dict spans so it can export to OpenTelemetry, Langfuse or Phoenix without touching call sites ([ADR-0001](docs/adr/0001-custom-pipeline-over-framework.md)).

## Reproducing

```bash
git clone <this repo> && cd ragcost
python -m venv .venv && source .venv/bin/activate
make install                      # pip install -e ".[dev,plots]"
cp .env.example .env              # set GEMINI_API_KEY and SEC_USER_AGENT

make ingest                       # download + parse the SEC filings in configs/sources.yaml
make golden                       # generate eval/golden.jsonl (~80 items)
make review                       # optional but recommended: hand-verify items
make smoke                        # 15-question dry run across all configs
make all                          # full benchmark + report + README update
```

Single question with a full trace:

```bash
ragcost ask "What is the surrender charge in the first contract year?" --config 07-routing
```

Override any setting without editing YAML, e.g. a cache-threshold sweep:

```bash
ragcost run --config 06-cache --set cache_threshold=0.88 --force
```

Models, pricing and thinking level are configuration, not code: `RAGCOST_STRONG_MODEL`, `RAGCOST_FAST_MODEL`, `RAGCOST_JUDGE_MODEL`, `RAGCOST_THINKING`, and [`configs/pricing.yaml`](configs/pricing.yaml). Unknown models raise rather than silently pricing at $0.

## Repository layout

```
configs/        experiments.yaml (cumulative ablations), pricing.yaml, sources.yaml
src/ragcost/
  ingest.py     EDGAR fetch (direct URL or CIK), HTML/PDF → line-oriented text
  chunking.py   fixed-window and paragraph-aware chunkers
  index.py      local embeddings, dense matrix + BM25, on-disk index keyed by chunking config
  retrieve.py   dense, BM25, RRF, cross-encoder rerank
  compress.py   extractive sentence-level context compression
  cache.py      semantic cache
  router.py     complexity-based model router
  pipeline.py   the RAG pipeline; every lever is a flag on PipelineConfig
  llm.py        Gemini wrapper: retries, token + cost accounting, budget guard
  tracing.py    per-request spans
  evalgen.py    golden-set generation, evidence validation, human review
  metrics.py    evidence-span retrieval scoring, percentiles
  judge.py      cached LLM-as-judge
  runner.py     experiment execution and aggregation
  report.py     results table, chart, README injection, diffs
tests/          offline tests with deterministic fakes (no API key, no model downloads)
docs/           ARCHITECTURE.md, EVAL_METHODOLOGY.md, adr/
```

## Design decisions

| ADR | Decision |
|---|---|
| [0001](docs/adr/0001-custom-pipeline-over-framework.md) | A small custom pipeline instead of LangChain/LlamaIndex, so token accounting and latency spans are first-class |
| [0002](docs/adr/0002-local-embeddings-reranker-numpy-index.md) | Local embeddings and reranker with a NumPy + BM25 index instead of a vector database |
| [0003](docs/adr/0003-evidence-span-ground-truth.md) | Retrieval ground truth is an evidence span, not a chunk id |
| [0004](docs/adr/0004-semantic-cache-and-paraphrase-eval.md) | Semantic cache evaluated by paraphrase recall *and* false-hit rate |
| [0005](docs/adr/0005-cost-controls-for-the-benchmark.md) | Minimal thinking, Flash-Lite judge, content-addressed judge cache, hard budget cap |

## Threats to validity

Stated plainly, because a benchmark that hides its weaknesses is not worth publishing.

- **Synthetic golden set.** Questions are LLM-generated from passages, which biases toward answerable, single-passage questions and toward the generator's phrasing. Human review reduces but does not remove this. Multi-document and adversarial questions are underrepresented.
- **Judge bias.** The judge is an LLM (a cheaper tier by default), and the generator and judge share a model family. Treat absolute scores as comparable *across experiments in this repo*, not as general accuracy. Re-judging a sample with a stronger model (`--judge-model`) is the recommended spot-check.
- **Small n.** With ~80 questions plus paraphrases per configuration, differences of a few points are within noise. The report shows counts so readers can judge.
- **Latency is environment-specific.** It depends on the CPU running local embedding and reranking and on provider load at run time. Compare rows within one run, not absolute values across machines.
- **Router and cache thresholds are tuned on the same set they are evaluated on.** Fine for demonstrating the trade-off; a production system needs a held-out split.
- **Cost excludes local compute** (embedding, reranking). It covers billed API tokens only.

## Roadmap

- Streaming and time-to-first-token as a second latency metric; async batching for throughput.
- Learned router (logistic regression over cheap features) trained on judged outcomes.
- Prompt caching of the static system prompt and context-prefix reuse.
- Held-out split for threshold tuning; confidence intervals via bootstrap on the report.
- Export spans to OpenTelemetry / Langfuse.

## License

MIT. Source documents are public SEC filings.