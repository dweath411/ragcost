# Evaluation methodology

## Golden set construction

1. Documents are split into paragraph chunks (~220 words, no overlap), filtered for length and alphabetic ratio to drop tables of contents and number-heavy boilerplate.
2. Chunks are sampled round-robin across documents so no filing dominates.
3. For each passage the generator model is asked for one question of a rotating type, a 1–3 sentence reference answer, a **verbatim evidence span** (≤40 words) and a paraphrase of the question. It may return `skip` for unusable passages.
4. **Validation:** the normalized evidence must be a substring of the normalized passage. Failures are discarded and counted. This guarantees the retrieval ground truth is a real span of the source text.
5. Items are written with `verified: false`. `ragcost review-eval` walks unverified items (keep / drop / edit answer). `ragcost run --verified-only` uses only reviewed items.

## Metrics

| Metric | Definition |
|---|---|
| Hit@k | Any retrieved chunk contains the evidence span (≥60% of word trigrams) |
| MRR | 1 / rank of the first hit, 0 if none |
| Context hit | The context actually sent to the generator still contains the evidence span |
| Correctness | Judge score vs reference answer: 0 / 0.5 / 1 |
| Faithfulness | Judge score of the answer vs the context sent: 0 / 0.5 / 1 |
| Abstain rate | Share of answers that return the abstention string |
| Cost / query | Mean billed generation cost; cache hits count as $0 |
| p50 / p95 latency | End-to-end wall clock for `pipeline.answer`, excluding judging |
| Cache paraphrase recall | Paraphrased queries answered from the cache with the *correct* source |
| Cache false-hit rate | Cache hits whose source question differs from the asked question |

## Protocol details

- All experiments see the same questions in the same order: originals first, then paraphrases of every k-th question (default one third).
- Models are warmed before timing; queries run sequentially so latency is not contaminated by concurrency.
- Pipeline generation is **never** disk-cached (that would erase the latency being measured). Judge and eval-generation calls **are** content-addressed cached.
- The judge sees the exact context given to the generator, so faithfulness is measured against what the model had, not against ideal retrieval.
- Cost uses provider-reported prompt, candidate and thinking token counts priced from `configs/pricing.yaml`.

## What this does not measure

Multi-turn behavior, adversarial or out-of-corpus questions beyond abstention, concurrent-load latency, and absolute answer accuracy against human-labelled ground truth. See *Threats to validity* in the README.
