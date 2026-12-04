# Yunseop Im

Applied AI & Full-Stack Engineer building production **engineering AI**, **agent harnesses**, **solver-verified 2D/3D CAD & PLM agents**, and **LLM post-training / evaluation** systems. Inventor on published US Patent Application **[US 2026/0212314 A1](https://patents.google.com/patent/US20260212314A1)**.

Right now I own the AI agent layer and full-stack workflows of a manufacturing PLM platform. At the core is a Codex/Hermes-style **agent harness** (multi-step execution loop, context compaction, MCP tool orchestration, pre/post-tool guardrails, checkpoint/rollback, and trace logging) driving 2D/3D CAD tools (CADCraft, SolidCraft) and PLM systems directly for design changes, multi-view BOM change propagation, and revision/lifecycle control. Because physical engineering lacks a compiler oracle, I build Python solver verification pipelines checking geometric interference, contact, and constraint integrity on agent-modified CAD assemblies, feeding structured diagnostics back into the harness for iterative self-repair. I also own post-training and on-premise serving end to end (engineering dataset construction, SFT/LoRA fine-tuning of Thinking Machines' Inkling 2 MoE, `SGLang`/`vLLM` serving on customer **NVIDIA Blackwell GPUs**, and golden-dataset benchmarks and regression evals gating releases), alongside hybrid RAG + knowledge-graph retrieval over 20,000+ drawings, BOMs, and revision histories with exact part and revision citations.

Outside product work, I built and operate a real-time multimodal AI agent SaaS on Cloudflare Workers and Durable Objects (MCP tool execution, per-tenant RAG, and idempotent multi-provider billing), contributed bug fixes and data-model documentation to [NVIDIA/NVSentinel](https://github.com/NVIDIA/NVSentinel/pulls?q=is%3Apr+author%3Asignalgap9-del), and am completing an M.S. in Computer Science (AI specialization) at Georgia Tech (B.S. Mechanical Engineering). I also study open-source Rust CAD agent ecosystems (SolidCraft, CADCraft) and how coding-agent harness architectures (Codex, Hermes, Qwen Code) transfer to mechanical engineering workflows. Most of my public repos and [writing](https://signalgap9-del.github.io/writing/) focus on what makes AI agents and deterministic systems dependable in production: harness engineering, RLVR & evaluation suites, bounded-latency simulation, tenant isolation, and PostgreSQL concurrency.

[Portfolio](https://signalgap9-del.github.io) · [Writing](https://signalgap9-del.github.io/writing/) · [US Patent](https://patents.google.com/patent/US20260212314A1) · [Resume](https://signalgap9-del.github.io/resume.html) · [LinkedIn](https://www.linkedin.com/in/yunseop-im-207a7215a/) · [signalgap9@gmail.com](mailto:signalgap9@gmail.com)

---

## Patent & Selected work

- **[US Patent Application US 2026/0212314 A1](https://patents.google.com/patent/US20260212314A1)** ([systems breakdown](https://signalgap9-del.github.io/writing/bounded-deterministic-simulation-patent.html)): *Port-to-inland freight operations support system with bounded forecast timing during peak congestion* — structure-bounded deterministic simulation holding per-interval compute constant across 50 to 50M event bursts (fixed 1,807,136 ops, CV 0.03179) via BFS partition caps, forward-only immutable snapshots, exclusive write authority, and deterministic partition-ID merge order.
- **[Independent AI SaaS (stealth)](https://signalgap9-del.github.io/projects/ai-copilot-saas.html)**: real-time multimodal AI agent SaaS, built and operated in production with a split-agent loop (video model + tool-driving agent session), Cloudflare Workers/Durable Objects edge runtime, multi-provider LLM routing via AI Gateway, per-tenant RAG, OpenMeter + BigQuery usage pipeline, and public MCP server.
- **[awesome-applied-ai-agents](https://github.com/signalgap9-del/awesome-applied-ai-agents)**: a working map of the applied AI agent engineering stack — harnesses, MCP tool use, post-training (SFT/LoRA), RL/RLVR, evals and benchmarks, inference serving, retrieval, and the Python/Rust infrastructure underneath.
- **[devin-harness](https://github.com/signalgap9-del/devin-harness)**: open-source harness for running autonomous AI agents safely (MIT) with hook lifecycle, deterministic `<50ms` exec/file guards, typed review gates, action ledger, and a 30-doc engineering corpus.
- **[production-starter](https://github.com/signalgap9-del/production-starter)**: supply-chain hardened GitHub service template (MIT) with SHA-pinned Actions, SLSA build provenance, OpenSSF Scorecard, CodeQL, TruffleHog secret scanning, Playwright smoke E2E, UK GDS ops standards, and ADRs.
- **[graphrag-lab](https://github.com/signalgap9-del/graphrag-lab)**: GraphRAG pipeline in pure Python stdlib combining BM25 + knowledge-graph expansion over SQLite, 8 tests, zero dependencies.
- **[FreightScaler](https://github.com/signalgap9-del/peachtree-dispatch)**: multi-tenant freight risk intelligence SaaS with React/TypeScript frontend, AWS serverless backend (Lambda, DynamoDB, Kafka/CDC), OR-Tools route optimization, and 24 ADRs.

## Writing

- [Bounded-time deterministic simulation under peak congestion (US 2026/0212314 A1): structure-bounded execution and why Rust fits](https://signalgap9-del.github.io/writing/bounded-deterministic-simulation-patent.html)
- [Agent harnesses, RLVR, and post-training: what changes when AI agents leave code for physical engineering](https://signalgap9-del.github.io/writing/agent-harnesses-rlvr-engineering.html)
- [Open-source Rust CAD tools and agent benchmarks: SolidCraft, CADCraft, CADBench & CADAgentBench](https://signalgap9-del.github.io/writing/cad-agents-rust-benchmarks.html)
- [PostgreSQL internals for multi-tenant backends: MVCC, SSI (40001), SKIP LOCKED, EXPLAIN BUFFERS & RLS](https://signalgap9-del.github.io/writing/postgres-internals.html)
- [Production AI agent architecture: open-source cores, pass^k evals (Inspect AI) & failure modes](https://signalgap9-del.github.io/writing/agent-architecture-evals.html)
- [Architecting a real-time multimodal agent SaaS: Durable Objects, AI Gateway, micro-USD ledgers & OpenMeter](https://signalgap9-del.github.io/writing/multimodal-agent-architecture.html)
- [GraphRAG for e-commerce: why product catalogs break naive RAG](https://signalgap9-del.github.io/writing/graphrag-ecommerce.html)
- [On-prem AI is a services business (opinion)](https://signalgap9-del.github.io/writing/onprem-ai-services.html)
- [Running LLM inference on customer GPUs: on-prem serving field notes](https://signalgap9-del.github.io/writing/onprem-llm.html)
- [Running autonomous AI agents safely: devin-harness teardown](https://signalgap9-del.github.io/writing/agents.html)
- [Building a real-time freight risk intelligence SaaS](https://signalgap9-del.github.io/writing/freightscaler.html)
- [Per-tenant RAG isolation in multi-tenant AI SaaS](https://signalgap9-del.github.io/writing/tenant-rag.html)
- [The production AI open-source stack worth adopting](https://signalgap9-del.github.io/writing/oss-stack.html)

## Stack

Python · Rust · TypeScript · Java · React · FastAPI · Node.js · Spring Boot · PostgreSQL · Redis · Kafka · gRPC · Qdrant · Docker · Kubernetes · AWS · GCP · Cloudflare · SGLang · vLLM · SFT / LoRA · Inkling 2 · MCP · Langfuse · NVIDIA Blackwell · 2D/3D CAD / PLM

## Availability & Links

- **Relocation & work authorization:** Open to relocation across the **Netherlands, EU, UK, and US**. Dutch **Zoekjaar** (Orientation Year) visa holder (no sponsorship required in the Netherlands, HSM-eligible); visa sponsorship welcome elsewhere.
- **Site:** [signalgap9-del.github.io](https://signalgap9-del.github.io) · **Patent:** [US 2026/0212314 A1](https://patents.google.com/patent/US20260212314A1) · **Resume:** [resume.html](https://signalgap9-del.github.io/resume.html) · **LinkedIn:** [yunseop-im-207a7215a](https://www.linkedin.com/in/yunseop-im-207a7215a/) · **Email:** signalgap9@gmail.com
