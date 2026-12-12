# ADR-0003: Retrieval ground truth is an evidence span, not a chunk id


## Context
Experiments change chunking, so chunk ids and boundaries differ across configurations. A golden set keyed on chunk ids would be valid for exactly one chunker.

## Decision
Each golden item stores a verbatim evidence span (≤40 words) validated against the source passage. A retrieved text is a hit if ≥60% of the span's word 3-grams appear in it. Lowercasing and tokenization make the match robust to punctuation and whitespace changes.

## Consequences
- (+) One golden set scores every chunking, retrieval, rerank and compression variant, including *post-compression* context (context hit).
- (+) Evidence validation at generation time guarantees the ground truth exists in the source.
- (−) A span split across two chunks may fail the 60% threshold in both. Mitigated by short spans and overlap; the threshold is a parameter.
- (−) Items whose answer needs several spans are scored on one span only.
