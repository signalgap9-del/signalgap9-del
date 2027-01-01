# Yunseop Im

AI Engineer (**ingkle**, starting Jan 2027) building the LLM agent and ML systems layer on ingkle's on-premise NAZARE / NAVIS platform for autonomous process operation of ultrasonic-assisted CNC machining lines producing brittle semiconductor equipment parts (SiC, alumina ceramics, quartz) under Korean national R&D programs: Python/PyTorch multivariate time-series ML & anomaly detection/RUL, tool-calling diagnostic agents (MCP, RAG over telemetry & technical docs), evaluation harnesses & offline replay, and SMT/solver-verified guardrails gating HITL actuation via OPC UA / PLCs on closed-network Kubernetes.

Independent work focuses on **verification-first agent systems and post-training infrastructure**: solver-checked action envelopes, execution-validated data curation (RLVR), standards-first equipment data planes, and deterministic operating harnesses around coding and engineering agents.

[Site & Writing](https://signalgap9-del.github.io) · [Research Program](https://signalgap9-del.github.io/research/) · [Resume](https://signalgap9-del.github.io/resume.html) · [LinkedIn](https://www.linkedin.com/in/yunseop-im-207a7215a/)

---

## Research agenda (independent)

Orchestration is rapidly commoditizing; the missing layer in industrial and physical AI is an independent proof gate that a self-modifying or tool-using system cannot argue with. My independent program — housed in **[LISA](https://github.com/signalgap9-del/laboratory-for-industrial-and-scientific-agents)** — investigates three concrete questions:

1. **Control-hierarchy placement.** Where learned components earn their place in equipment hierarchies (supervisory diagnosis, excursion triage, offline recipe optimization) and where execution must remain deterministic inside hardware envelopes and interlocks.
2. **Standards-first data and interface planes.** How equipment-native protocols (SECS/GEM, SEMI EDA, OPC UA, high-rate PLC/CNC telemetry) connect to agent-facing interfaces (MCP, safety kernels) without semantic loss at collection or silent tag-provenance failures.
3. **Evaluation and world-model verification.** Whether offline replay gates, sealed OOD splits, and JEPA-family latent world models (evaluated strictly as surprise-score channels against deterministic SPC baselines) can measurably separate genuine capability from proxy exploitation — treated as measurable rather than settled.

---

## Selected open-source & verified work

- **[LISA — Laboratory for Industrial and Scientific Agents](https://github.com/signalgap9-del/laboratory-for-industrial-and-scientific-agents)** *(independent research)*: Open-source, offline-first verification control plane and recursive-improvement harness for domain agents. Independent verifiers, never the solver, decide correctness; hash-chained evidence bundles replay offline; Z3-backed SMT validation checks agent action proposals against coupled, state-dependent, and temporal process-envelope constraints with provenance. Components include infrastructure verification contracts, an OpenCASCADE geometric oracle (`src/lisa/cad`), verifier-filtered SFT/QLoRA/DPO post-training pipelines, an MCP server exposing verification to Claude Code/Codex, and 55+ primary-source working documents across semiconductor equipment operations, L0–L5 vertical integration, industrial connectivity, evaluation harnesses, and latent world models. The reproduction program includes the CPU-only InSpatio-R2S2R offline evaluation/gate pipeline as one component.
- **[NVIDIA / NVSentinel](https://github.com/NVIDIA/NVSentinel)** *(upstream contributions)* — Merged PRs [#1533](https://github.com/NVIDIA/NVSentinel/pull/1533) (post-reboot journald scanning correctness fix preserving early GPU XID fault events) and [#1535](https://github.com/NVIDIA/NVSentinel/pull/1535) (consolidated `HealthEvent` data-model reference for the fault-remediation pipeline).
- **[LivePair](https://livepairai.com)** *(independent product)* — Continuous-perception agent system operated since Aug 2026: screen/audio stream in as rolling video segments (not per-turn screenshots), split perception/action lanes, tenant-isolated retrieval, MCP server, usage metering, production deployment controls. Architecture comparison with OpenAI's Skydive, which shipped the same input paradigm four months later: [continuous-perception agents](https://signalgap9-del.github.io/writing/continuous-perception-agents-skydive.html).
- **[devin-harness](https://github.com/signalgap9-del/devin-harness)** — Deterministic operating layer for agentic repositories: lifecycle hooks, execution/file guards, action ledger, and typed review gates.
- **[production-starter](https://github.com/signalgap9-del/production-starter)** — Supply-chain-hardened service template with SHA-pinned CI, SLSA provenance, CodeQL, Playwright E2E, and ADR workflows.
- **[FreightScaler](https://github.com/signalgap9-del/peachtree-dispatch)** & **[US 2026/0212314 A1](https://patents.google.com/patent/US20260212314A1)** — Real-time freight risk intelligence system (AWS serverless, OR-Tools VRP, 24 ADRs) and pending US patent application on bounded-timing port-to-inland operations support.

---

## Background & availability

- M.S. Computer Science (AI specialization, Mar 2027), Georgia Institute of Technology · B.S. Mechanical Engineering.
- Previously built and owned the applied AI layer for a manufacturing-design startup (Temporal-orchestrated CAD/PLM agents, YOLO + VLM parsing of P&IDs/2D drawings, automated English owner technical-comment resolution and PCF review behind human-approval gates, ontology-backed Kafka/Dagster/dbt/DuckDB platform, Cedar policy gates, air-gapped k3s/vLLM deployment) and operated carrier-grade 5G OpenStack infrastructure.
- South Korean citizen based in South Korea. Open to AI engineering roles across the Netherlands, Europe (DE / EU / UK), and the US (agent tooling platforms, verifiable agent systems, physical AI, post-training infrastructure): Dutch Orientation Year (Zoekjaar) visa eligible upon Mar 2027 M.S. CS graduation, no NL sponsorship needed (IND reduced HSM salary criterion eligible).
