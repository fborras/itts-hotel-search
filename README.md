# ITTS — Inspirational and Trustable Travel Search

A natural-language hotel search engine that matches what a traveller **means** ("a quiet nature escape", "action and adventure, I love sea sports") while guaranteeing what they **require** (dates, budget and no price changes, keeping the hotel's own distribution rules). It combines a deterministic filtering stage with hybrid lexical + dense retrieval, and every pipeline change is measured by an offline evaluation harness.

Built independently between June and September 2026 as my Master's capstone (Master's in AI applied to Financial Markets, Universitat de Barcelona). The pilot uses a synthetic corpus of hotels in Mallorca and Ibiza, with both hard data (rates, availability, rules) and qualitative data (descriptions, reviews).

> **About this repository.** This is a showcase: it documents the problem, the design decisions, the evaluation and how it was built. The source code is private and I'm happy to walk through it live.

<!-- DEMO: replace with your GIF or screenshots of the Travel Concierge, then delete this comment -->
<!-- ![ITTS Travel Concierge demo](media/demo.gif) -->

---

## The problem

Travel search is split in two. Inspiration happens on social media, in conversations, on Google; booking happens on OTAs that only understand rigid fields: destination, dates, price, stars. The traveller has to translate *"somewhere hippy with good food for a weekend in October, max €500"* into filters by hand, and anything about atmosphere or experience is lost on the way.

OTAs and hotels both lose value by not reaching the right customers. The information exists, but it is highly fragmented and search relies on deterministic filters. Big travel tech players have already launched MCP servers, but they lack the ontology and data needed to search by intent.

Closing this gap has two hard requirements in a real travel business:

- **Trust.** Prices are dynamic and hotels impose sales rules (minimum stay, closed-to-arrival, occupancy). A result that is unavailable, over budget or unsellable is worse than no result.
- **Economics.** Intermediaries run on 5–8% margins and very high search volumes, so the search kernel has a budget of around one second end to end, and any AI cost has to pay for itself in conversion.

## What I built

A modular, three-stage search kernel behind a FastAPI `POST /search` endpoint, plus a conversational **Travel Concierge** UI and an evaluation back office that compares search methods side by side.

![ITTS architecture](docs/architecture.svg)

| Step | What it does | Technology |
|---|---|---|
| **A · Query understanding** | Splits the prompt into hard slots (dates, duration, money, party size, destinations, amenities) and soft "vibe" intents; optionally rewrites/expands the query | Duckling + FlashText (deterministic, no LLM cost); `gpt-oss-20b` for rewrite, toggleable |
| **1 · Hard filters** | Exact inventory matching: availability, min/max stay, CTA/CTD, occupancy, destination, budget cap (≤10% overage), amenities | Pure Python, immutable predicates. No models, no embeddings |
| **2 · Hybrid retrieval** | Ranks only the hotels that survived Stage 1, by keyword and by meaning, then fuses the two lists | BM25S + BAAI/bge-m3 dense embeddings, Reciprocal Rank Fusion (c=60) |
| **3 · Rerank** | Reorders the top candidates for the individual traveller | Pass-through today; cross-encoder / late-interaction planned (Experiment 5) |

Each result carries telemetry and explainability: the keywords and semantic intent detected, per-result scores, and why the order changed.

## Why hybrid retrieval *plus* deterministic filtering

- **Some questions have one right answer.** A price ceiling, a check-in date or a minimum stay is either met or not. Those are deterministic filters.
- **Some don't.** "Charming", "romantic", "young atmosphere" describe *being* somewhere, not deterministic attributes you can tick. That's where embeddings earn their keep.
- **Neither retriever is enough alone.** BM25 misses synonyms and implied intent; a single dense vector has a proven capacity limit on queries that combine attributes (Weller et al., 2026). Fusing both with RRF avoids having to calibrate their incompatible score scales.
- **Filters first, AI second, is also the cheap order.** Stage 1 shrinks the candidate set before any embedding work, which matters when dense retrieval adds hundreds of milliseconds per query in published benchmarks.

The principle generalises beyond travel: use AI where the request is ambiguous, and rules where it isn't. Any product where users talk in intent but the inventory is stored as structured data (property search, financial research) has the same shape.

## Evaluation

The kernel is evaluated offline on a shared query set with ground-truth relevance judgements. **nDCG@10 is the primary metric**; Recall@10, MRR and 1/Ratio@10 are tracked alongside it, and each run writes a frozen 43-column results schema so experiments stay comparable.

Every stage can be switched on or off by YAML config, which turns the architecture into an experiment plan:

| Experiment | Lexical | Dense | Multi-vector | Fusion | Rerank | Status |
|---|---|---|---|---|---|---|
| 1 · Baseline | BM25S | – | – | – | – | ✅ Done |
| 2 · Hybrid | BM25S | BGE-M3 | – | RRF | – | ✅ Done |
| 3 · Late interaction | BM25S | optional | ColBERT-style (PyLate) | RRF / MaxSim | – | Planned |
| 4 · Sparse semantic | BM25S | – | SSR | TBD | – | Planned |
| 5 · Production default | best of 1–4 | | | | Cross-encoder / SLM | Planned |

**Results so far (Exp 1 vs Exp 2)**, means over 5 seed queries on a 20-hotel synthetic inventory:

| Run | nDCG@10 | Recall@10 | Semantic Recall | Deterministic accuracy | Latency P50 | Latency P95 |
|---|---|---|---|---|---|---|
| exp1_bm25s | **0.889** | 0.90 | – | 1.00 | **0.5 ms** | **149 ms** |
| exp2_hybrid (BM25S + BGE-M3, RRF) | 0.808 | **1.00** | 0.78 | 1.00 | 6,298 ms | 10,105 ms |

What this tells me:

- **Hybrid finds everything, but ranks it worse.** Adding dense retrieval lifted Recall@10 from 0.90 to 1.00: on the query where BM25 missed half the relevant hotels ("rustic countryside farm with olive trees…"), hybrid found all of them. But nDCG@10 fell from 0.889 to 0.808, because RRF fusion reordered BM25's top results and pushed some of the most relevant hotels further down the list.
- **Trust held in both.** Deterministic accuracy is 1.00 in every run: no result broke a date, budget or sales rule, because Stage 1 enforces those before any ranking happens.
- **Dense retrieval is the cost problem.** Unoptimised, it takes the kernel from sub-millisecond to seconds per query, an order of magnitude beyond the ~1 s budget a travel API can afford.

That is the case for the next experiments: a reranker (Exp 5) to recover precision on top of hybrid recall, and late-interaction or sparse semantic retrieval (Exp 3–4) to bring latency back within budget. The sample is deliberately small, so I read these results as direction, not proof of production lift.

To keep the numbers honest, the hotels and reviews were generated by one set of LLMs and semantically labelled by a different one, and the gold labels are **never** indexed: only the raw description and reviews are searchable. Details: [docs/evaluation.md](docs/evaluation.md).

The business metrics that ultimately matter in travel (look-to-book and conversion) need live traffic, so the next step is an A/B pilot with a travel SME.

## How I built it

The first version was vibe-coded in Cursor and wasn't maintainable, so I rebuilt it from scratch using **spec-driven development** with a team of Cursor agents on OpenRouter: a strong model as retrieval architect and orchestrator, cheap models as stage engineers, and separate models as PR reviewers. Architecture decisions are recorded as ADRs. Total model spend for the coding agents: about €34. Details and lessons: [docs/how-i-built-it.md](docs/how-i-built-it.md).

The design is grounded in a review of 2025–2026 information-retrieval research: [docs/research-notes.md](docs/research-notes.md).

## Stack

Python 3.11 · FastAPI · Pydantic v2 · Duckling · FlashText · bm25s · sentence-transformers (BAAI/bge-m3) · RRF · gpt-oss-20b via an LLMProvider abstraction · OpenRouter · pytest · matplotlib · Cursor

## Limitations

- Synthetic data and small scale: no stress or cost test at production volume yet.
- Complex multi-constraint prompts ("two kids, one loves animals, the other won't walk more than ten minutes") still need richer data or a domain-tuned model.
- Stage 3 reranking and Experiments 3–5 are not implemented yet.
- All data used is synthetic and simulates patterns of data distribution of destinations, type of hotels and customer reviews. 

## About me

Product leader with 25+ years in travel technology at Hotelbeds / HBX Group, most recently Product Director across pricing, booking operations, payments and FX. ITTS is a personal project that shows how I believe travel search should work for the traveller.

[LinkedIn](https://www.linkedin.com/in/francisca-borras)

© 2026 Francisca Borras Vives. All rights reserved.
