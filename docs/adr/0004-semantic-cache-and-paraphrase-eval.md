# ADR-0004: Semantic cache, evaluated by paraphrase recall and false-hit rate

## Context
A semantic cache saves the most on repeated intents, but in this domain near-identical questions have different answers ("surrender charge in year 2" vs "year 3"). A cache that is only measured by hit rate will look great while returning wrong answers.

## Decision
Cache on query-embedding cosine similarity with threshold τ (default 0.92, configurable). Evaluate by adding paraphrases of a third of the questions after the originals, and tag each cache entry with its source question. Report:
- **paraphrase recall:** paraphrases answered from the cache with the correct source;
- **false-hit rate:** hits whose source differs from the question asked.

## Consequences
- (+) The cost saving is reported together with its quality risk; τ can be swept with `--set cache_threshold=`.
- (−) The workload is synthetic; real traffic repetition rates differ. The reported saving is therefore a *function of the repeat rate*, not a forecast.
- (−) A cache hit skips retrieval, so retrieval metrics for hits describe the cached query's retrieval.
