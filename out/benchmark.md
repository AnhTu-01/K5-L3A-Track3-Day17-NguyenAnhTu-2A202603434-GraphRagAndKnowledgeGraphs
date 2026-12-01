# Benchmark results

25 questions · generator = MODEL_STRONG (`baidu/ernie-5.5-flash-preview:free`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0 / 0 · fast 0 / 0

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 34% | 0% | 6.32 | 1.0 | 41 / 76 | 0.0000 | 0 |
| flat | 94% | 93% | 5.87 | 1.0 | 1051 / 70 | 0.0000 | 0 |
| agentic | 98% | 92% | 17.68 | 2.2 | 1996 / 103 | 0.0000 | 0 |
| wiki | 60% | 96% | 1.63 | 1.0 | 1960 / 40 | 0.0000 | 0 |
| graph | 78% | 72% | 8.04 | 1.0 | 2495 / 70 | 0.0000 | 0 |
| hybrid | 88% | 96% | 3.47 | 1.0 | 2510 / 291 | 0.0000 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 50% | 75% | 100% | 25% | 50% | 75% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 0% | 50% |
| cross_component (n=3) | 17% | 83% | 100% | 0% | 100% | 100% |
| multi_hop (n=4) | 12% | 100% | 100% | 75% | 75% | 88% |
| single_hop (n=13) | 42% | 100% | 100% | 65% | 81% | 88% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 22 | 35510 / 23920 | 149.6 | 0.0 |
| graph | 110 | 130582 / 29289 | 525.8 | 0.0 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 | 0.0 |
| q04 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 0.0 | 0.0 | 0.5 |
| q08 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 0.5 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 0.0 | 0.5 |
| q12 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 0.5 |
| q20 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q22 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
