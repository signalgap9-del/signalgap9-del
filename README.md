# Hi, I'm Yunseop Im

I build and study **applied AI systems** — agents that can be checked, measured, and reproduced. MS-level ML training (Georgia Institute of Technology / OMSCS), now working toward research-engineer depth in inverse problems, optimization, and neuro-symbolic verification. The question guiding my work is simple: what helps an agent remain dependable when it enters real-world workflows? My applied domain is **semiconductor equipment manufacturing** — on-premise, air-gapped environments where a wrong agent action can damage physical equipment.

I am currently most interested in the infrastructure around the model:

- agent harnesses, tool use, and repair loops
- **evaluation**, machine-checkable **verifiers**, and feedback oracles
- **post-training** — SFT/QLoRA, RLVR, and distillation — plus **RL environments** and data engines that turn failures into training signal
- **inference systems** where latency, cost, memory, and reliability shape product quality
- **scientific/physical simulation** as ground truth for engineering agents
- **operational ontologies** — objects, links, typed actions, SHACL shapes as the oracle layer, MCP-served knowledge graphs — the Palantir/Skywise pattern reimplemented openly

I try to make the work tangible: small public artifacts, explicit limitations, runnable tests, and writing that separates what is measured from what is still a hypothesis. I am based in South Korea, write in English, and enjoy working with international collaborators.

## Current focus

- Building **[practicum](https://github.com/signalgap9-del/practicum)**, an offline-first control plane for building and verifying domain-specialized agents: solver tasks, independent verifiers, replayable evidence — extended into a post-training loop where verified failures become training signal, eval gates decide releases, and serving is one OpenAI-compatible adapter.
- Building **[vericad](https://github.com/signalgap9-del/vericad)**, a verification oracle for CAD-generating agents: geometric constraints become structured feedback for self-repair loops and RLVR-style reward pipelines.
- Curating **[awesome-applied-ai-agents](https://github.com/signalgap9-del/awesome-applied-ai-agents)**, a working map across agent harnesses, MCP, post-training, RL/RLVR, evaluation, retrieval, and inference serving.
- Studying how compiler-like feedback loops can transfer from software agents into engineering design, scientific computing, and physical simulation.
- Applying this stack in **semiconductor equipment manufacturing**: agents operating engineering software and high-frequency equipment telemetry (CNC/PLC — FANUC, Mitsubishi), ontology-grounded retrieval over manufacturing knowledge (ISA-95/SEMI vocabulary), and inverse-problem-flavored inference over equipment data.
- Turning engineering lessons into open, **reproducible artifacts** rather than claim-heavy demos.
- Mapping how US, European, and Chinese AI organizations frame agentic RL, evaluation, data engines, and deployment infrastructure — then turning those ecosystem signals into concrete build plans.

## Selected public artifacts

- **[practicum](https://github.com/signalgap9-del/practicum)** — offline-first control plane for domain-specialized agents: independent verifiers decide correctness (never the solver), evidence is hash-pinned and replayable without provider or network, and a training-loop extension turns verified failures into post-training data with inspect-style eval gates and a single OpenAI-compatible serving port (vllm/sglang/RunPod).
- **[vericad](https://github.com/signalgap9-del/vericad)** — machine-checkable physical validity for CAD-generating agents on a real CAD kernel: interference, coaxiality, clearance, and insertion checks produce structured verdicts for agent feedback and RLVR reward pipelines.
- **[practicum](https://github.com/signalgap9-del/practicum)** — offline-first control plane for domain-specialized agents: independent oracles, replayable evidence bundles, and a post-training loop spine — verification-filtered datasets, SFT/QLoRA/DPO training, vLLM serving, and strict pass^k promotion gates.
- **[awesome-applied-ai-agents](https://github.com/signalgap9-del/awesome-applied-ai-agents)** — a curated map of the applied agent stack: harnesses, MCP, post-training, RL/RLVR, evaluation, retrieval, inference serving, and the Python/Rust infrastructure underneath.
- **[devin-harness](https://github.com/signalgap9-del/devin-harness)** — an operating layer for agentic repositories: deterministic pre-tool guards, lifecycle hooks, action ledgers, typed review gates, and a production engineering corpus.
- **[graphrag-lab](https://github.com/signalgap9-del/graphrag-lab)** — a dependency-free GraphRAG experiment in pure Python and SQLite, with tests and explicit notes on what is verified versus prototype.
- **[production-starter](https://github.com/signalgap9-del/production-starter)** — supply-chain-hardened repository scaffolding with pinned CI, SLSA provenance, security scanning, E2E, and ADR/intent workflows.
- **[FreightScaler](https://github.com/signalgap9-del/peachtree-dispatch)** — a multi-tenant freight-risk intelligence system covering route risk, optimization, operational documentation, and architecture trade-offs.

## How I work

- Start from the user-visible or machine-checkable contract.
- Treat evaluation as part of the system, not as a report written afterward.
- Prefer short feedback loops, traces, tests, and honest failure modes over vague claims.
- Leave artifacts that other people can run, inspect, challenge, and extend.

## Writing and public record

- [Writing](https://signalgap9-del.github.io/writing/) — notes on agent harnesses, RLVR, CAD agents, inference, GraphRAG, tenant isolation, and production systems.
- [US patent application US20260212314A1](https://patents.google.com/patent/US20260212314A1) — a pending application on bounded-time freight-network simulation.

I enjoy working with people who value clear thinking, measured claims, and kind, direct feedback. If an artifact here is useful — or if you see a way to improve it — I would be glad to hear from you.

[Portfolio](https://signalgap9-del.github.io) · [Writing](https://signalgap9-del.github.io/writing/) · [Resume](https://signalgap9-del.github.io/resume.html) · [LinkedIn](https://www.linkedin.com/in/yunseop-im-207a7215a/) · [Email](mailto:signalgap9@gmail.com)

*꾸준히 만들고, 검증하고, 공개합니다.*
