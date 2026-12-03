# Evaluation

ITTS is built so that search quality is measured, not judged by looking at a few queries. Every stage can be switched on or off by configuration, every run is scored on the same query set, and results are written to a fixed schema so experiments can be compared over time.

## Harness

- **Single entry point:** `python -m eval.run_eval --config configs/<experiment>.yaml`. The config is validated before the run starts.
- **Ground truth:** a shared query set and qrels mapping each query to its relevant `property_id`s, used by every experiment.
- **Results contract:** a frozen 43-column CSV schema. Changing it requires a dedicated large-PR review.
- **Reporting:** grouped bar charts and quality-vs-latency Pareto bubble charts, generated per experiment.

## Metrics

| Metric | Role | What it tells me |
|---|---|---|
| **nDCG@10** | Primary | Quality of the first page, rewarding the most relevant hotels near the top (graded, 0–1) |
| Recall@10 | Secondary | Share of all relevant hotels that make the top 10 |
| MRR | Secondary | How early the first relevant hotel appears |
| 1/Ratio@10 | Secondary | How close returned results are to the true nearest neighbours in embedding space (Dimitropoulos & Mamoulis, 2026), which penalises approximate search less unfairly than Recall@k |
| Semantic Recall | Tracked | Doesn't penalise missing neighbours that are semantically irrelevant (Kuffo et al., 2026) |
| Latency P50/P95, cost per query | Operational | Targets: under 100 ms for API, 500 ms for web |
| Deterministic accuracy | Operational | Share of results whose availability and total price are valid at query time |

## Experiment plan

| Experiment | Configuration | Question it answers | Status |
|---|---|---|---|
| 1 · Baseline | BM25S only | What does keyword search alone achieve? | Done |
| 2 · Hybrid | BM25S + BGE-M3, RRF (c=60) | Does adding dense retrieval improve relevance? | Done |
| 3 · Late interaction | BM25S + ColBERT-style multi-vector (PyLate) | Does token-level matching capture inspirational terms better? | Planned |
| 4 · Sparse semantic | BM25S + SSR sparse projection | Can we get semantic quality at inverted-index latency? | Planned |
| 5 · Production default | Winner of 1–4 + reranker | What do we ship? | Planned |

## Results so far

<!-- FILL IN: exact values from your eval CSV -->

| Run | nDCG@10 | Recall@10 | MRR | 1/Ratio@10 | P95 latency |
|---|---|---|---|---|---|
| exp1_bm25s | [x.xx] | ≈0.90 | [x.xx] | [x.xx] | [ms] |
| exp2_hybrid | [x.xx] | 1.00 | [x.xx] | [x.xx] | [ms] |

Hybrid retrieval scored higher than the keyword baseline. These are partial results on a pilot corpus and need validating on real hotel data and live traffic.

## Guarding against flattering numbers

Synthetic data can inflate retrieval metrics if the same model writes the data and the queries "understand" it. Three safeguards:

1. **Different models for data and search.** Hotels and reviews were generated with Claude and DeepSeek; the search stages use different models.
2. **Two-step generation.** Raw hotels are generated first; a separate LLM then reads the text and fills in the inspirational ontology fields. This reproduces the kind of inconsistency real data has.
3. **No leakage into the index.** Gold metadata (vibe tags, niche categories) is excluded from the search index by an explicit architecture rule. Only the raw description and reviews are searchable.

Known residual risk: query rewriting (HyDE) and dense retrieval currently use the same embedding model, BAAI/bge-m3, which can bias results towards itself. That's the next thing to separate.

## Corpus

Synthetic hotels in Mallorca and Ibiza, split roughly 65/35 to mirror reality, each with descriptions and synthetic reviews. [FILL IN: number of hotels and queries the reported runs used.]

Synthetic data was a deliberate choice over scraping: it avoids copyright on hotel content and reviews, stores no personal data, and let the work focus on search. The next step is real inventory through a pilot with a travel company.
