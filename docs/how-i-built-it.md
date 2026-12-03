# How I built it: from vibe coding to spec-driven development

I built ITTS on my own, in Python, in about three months:

- **June:** data model, ontology, learning embeddings for information retrieval.
- **July:** first prototype, synthetic data generation, idea validation with travel-industry experts, search pipeline design.
- **August:** model selection, agent-based rebuild, documentation.

## The pivot

The first version was vibe-coded in Cursor. It ran, but the code wasn't maintainable, and correcting AI-generated code to reasonable engineering standards was costing more than it saved. So I threw it away and rebuilt the whole application with **spec-driven development (SDD)**: requirements and architecture written first, then implemented by AI agents against those specs, with review gates on every change.

## The agent team

Agents are defined as Cursor custom modes and run through OpenRouter, which gives one budget across providers and lets me swap models without changing code. The principle: pay for reasoning where decisions are made, use cheap models where the spec already says what to do.

| Role | Model | Responsibility |
|---|---|---|
| Senior Retrieval Orchestrator | openai/gpt-5.6-sol | IR architecture and algorithm decisions; orchestrates the other agents |
| Stage engineers (Stage 1, 2, 3), Query Understanding, Eval & Metrics, Data/Ontology, Concierge UI, QA | deepseek/deepseek-v4-flash | Implementation and tests against the spec |
| API / Platform Engineer | anthropic/claude-3.5-sonnet | FastAPI contracts, LLM interface, component registry |
| Task-level Reviewer | openai/gpt-4o | Checklist review on every PR |
| Final Staff Reviewer | openai/o3-mini | Audit for drift, duplicate and dead code, broken contracts |
| Tech Writer / Git Governor | openai/gpt-4o / gpt-4o-mini | Documentation; branch hygiene, templates, hooks |

**Total model spend for building the application: about €34.**

## Governance

- **Architecture Decision Records** for every locked decision: three-stage kernel, swappable providers, BM25S as the lexical engine, no gold fields in the index, stateless `/search` with explicit defaults, and so on. A master plan plus a contradictions log is the single source of truth.
- **Two separate model zones:** coding agents use OpenRouter slugs; the travel app's runtime uses `gpt-oss-20b` + `bge-m3`. They're never mixed.
- **Provider abstraction:** no vendor SDK inside the pipeline; model slugs live only in config.
- **Git:** GitHub flow, trunk-based, conventional commits, protected `main`, mandatory task review on every PR and a staff-level review on medium and large PRs.
- **Experiments as config:** each experiment is a versioned YAML file, so any result can be reproduced.

## Research workflow

The design rests on 2025–2026 papers (see [research-notes.md](research-notes.md)). Because there are so many of them, I used NotebookLM to triage which ones mattered for ITTS and to get through them quickly.

## What I learned

- **Start building early.** The real questions only appear once a prototype exists, and decisions get better from that point on.
- **Agents make code cheap, not judgement.** They don't follow engineering or security good practice unless they're made to. Senior technical knowledge is still needed to direct them and to make the tokens count.
- **Demos and products are different things.** Without that oversight you can produce a demo that proves a business model. You can't produce something a company can trust with revenue and customers. In any acquisition of an AI-built product, a code and security audit should price in the refactor.
- **Writing specs is product work.** Precise requirements, explicit trade-offs and measurable acceptance criteria are what made the agents productive. That's the same discipline as running a product team.
