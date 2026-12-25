# Yunseop Im

AI Engineer at **ingkle** — physical AI for semiconductor manufacturing equipment under Korean national government-funded R&D programs: fault detection and classification, predictive maintenance, and solver-verified automation over equipment sensor traces.

Independent research direction: verification-first agent systems, where independent oracles decide correctness and replayable evidence feeds post-training.

**Availability:** open to Applied AI / AI Systems roles in Europe (Germany, Netherlands) and the US — Netherlands orientation-year (Zoekjaar) visa holder, no sponsorship required in NL

[Portfolio](https://signalgap9-del.github.io) · [Writing](https://signalgap9-del.github.io/writing/) · [LinkedIn](https://www.linkedin.com/in/yunseop-im-207a7215a/)

## Core stack

**Languages** — Python, TypeScript/JavaScript, Java, SQL

**Post-training** — PyTorch, TRL/PEFT (SFT/QLoRA), DPO correction pairs, verifier-filtered trajectory datasets, golden datasets, pass^k regression gates

**Inference & serving** — vLLM, SGLang, quantization, guided decoding, customer-controlled on-premise deployment

**Agent systems** — MCP tool orchestration, multi-step execution harnesses, guardrails, checkpoint/rollback, solver-backed verification of agent-proposed actions

**Infrastructure** — AWS serverless (Lambda, DynamoDB, CloudFront), GCP, Cloudflare Workers/Durable Objects, Terraform, supply-chain-hardened CI (SHA-pinned actions, SLSA provenance, CodeQL, E2E gates)

## Selected work

- **[LISA](https://github.com/signalgap9-del/laboratory-for-industrial-and-scientific-agents)** — Laboratory for Industrial and Scientific Agents: verification control plane for domain agents. Independent oracles, replayable evidence bundles, verifier-filtered post-training, strict pass^k promotion gates. Runs locally, on AWS/GCP/RunPod, air-gapped.
- **Physical AI & world models** *(LISA track, active)* — world models, simulation-gated reinforcement learning, and three-frequency control boundaries for precision industrial systems. [Technical analysis](https://signalgap9-del.github.io/writing/physical-ai-control-boundaries.html).
- **[LivePair](https://livepairai.com)** — autonomous video-input agent SaaS: continuous multimodal perception, tool-using sessions, tenant-isolated knowledge, usage metering, payment reconciliation. Built and operated solo in production.
- **[devin-harness](https://github.com/signalgap9-del/devin-harness)** — deterministic operating layer for agentic repositories: full hook lifecycle, exec/file guards, action ledger, typed review gates.
- **[production-starter](https://github.com/signalgap9-del/production-starter)** — supply-chain-hardened service template: SHA-pinned CI, SLSA provenance, security scanning, Playwright E2E, ADR workflows.
- **[FreightScaler](https://github.com/signalgap9-del/peachtree-dispatch)** — real-time freight risk intelligence SaaS: AWS serverless backend, OR-Tools VRP optimization, multi-tenant quotas, 24 ADRs, promote/rollback CI/CD.
- **[US 2026/0212314 A1](https://patents.google.com/patent/US20260212314A1)** — pending patent application: port-to-inland freight operations support with bounded forecast timing.
- **[NVIDIA NVSentinel](https://github.com/NVIDIA/NVSentinel)** — merged PRs [#1533](https://github.com/NVIDIA/NVSentinel/pull/1533) (post-reboot journal scanning fix) and [#1535](https://github.com/NVIDIA/NVSentinel/pull/1535) (HealthEvent data-model reference).

## Writing

Long-form technical analysis at [signalgap9-del.github.io/writing](https://signalgap9-del.github.io/writing/) — agent harness anatomy, RLVR engineering, production agent operations, control boundaries for physical AI. Every claim traced to dated, verifiable sources.
