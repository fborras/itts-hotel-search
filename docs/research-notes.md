# Research notes: why the architecture looks the way it does

A short summary of the 2025–2026 information-retrieval research behind ITTS's design choices. The full review is in my capstone report.

| Finding | Source | Design consequence in ITTS |
|---|---|---|
| A single dense vector can only express a limited number of distinct top-k result sets; state-of-the-art embedders fail on simple queries that combine attributes | Weller et al., *On the Theoretical Limitations of Embedding-Based Retrieval* ([arXiv 2508.21038](https://arxiv.org/pdf/2508.21038)) | Pure dense search isn't enough for travel inspiration: hard constraints go to a deterministic stage, and retrieval is hybrid |
| Embedding-based retrieval in travel must cope with dynamic inventory, a multi-stage funnel and flexible dates, and offline evaluation must correlate with bookings | Abdool et al., Airbnb ([arXiv 2601.06873](https://arxiv.org/pdf/2601.06873)) | Availability and price take precedence over semantics; offline evaluation is built in from the start |
| Retrieval is a large share of agentic workflows' tool calls and tokens; dense late-interaction retrieval adds hundreds of milliseconds per query, versus under 20 ms for sparse methods | Zhang et al., *TeaRAG* ([arXiv 2511.05385](https://arxiv.org/pdf/2511.05385)) | LLMs are kept off the hot path where possible; deterministic parsers (Duckling, FlashText) do first-pass extraction |
| Sparse autoencoders can turn dense/multi-vector representations into vocabularies an inverted index can serve, bringing late-interaction quality to tens of milliseconds | Clavié et al., *Latent Terms* ([arXiv 2605.29384](https://arxiv.org/pdf/2605.29384)); Guo et al., *Single-Stage Sparse Coding* ([arXiv 2605.30120](https://arxiv.org/html/2605.30120v3)) | Experiment 4 tests sparse semantic retrieval as the likely production path |
| Multi-vector models can be fine-tuned efficiently and beat both dense bi-encoders and lexical baselines on domain tasks | Aarsen, Hugging Face ([blog](https://huggingface.co/blog/train-multi-vector-encoder)) | Experiment 3 tests ColBERT-style late interaction for inspirational terms like "boho" or "serene" |
| Recall@k unfairly penalises approximate nearest-neighbour search; distance-ratio metrics track what matters at lower cost | Dimitropoulos & Mamoulis ([arXiv 2606.04522](https://arxiv.org/pdf/2606.04522)) | 1/Ratio@10 is tracked alongside nDCG@10, Recall@10 and MRR |
| Short queries compared against long documents land in different regions of the embedding space | Asymmetric representation mismatch | HyDE: generate a hypothetical hotel description from the query before embedding it |
| RRF merges ranked lists from engines with incompatible score scales | Cormack, Clarke & Büttcher, SIGIR 2009 | RRF (c=60) fuses BM25S and BGE-M3 rankings |

Main textbook: Grainger, Turnbull & Irwin, *AI-Powered Search* (Manning, 2024).
