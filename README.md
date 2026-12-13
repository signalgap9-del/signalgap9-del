# Hi, I'm Yunseop Im

I build and study **applied AI systems** — agents that can be checked, measured, and reproduced. MS-level ML training (Georgia Institute of Technology / OMSCS), working toward research-engineer depth in inverse problems, optimization, and neuro-symbolic verification. The question guiding my work: what keeps an agent dependable when it enters real-world workflows? My target domain is **semiconductor equipment manufacturing** — on-premise, air-gapped environments where a wrong agent action can damage physical equipment.

I am currently most interested in the infrastructure around the model:

- agent harnesses, tool use, and repair loops
- evaluation, machine-checkable verifiers, and feedback oracles
- post-training — SFT/QLoRA, RLVR, distillation — and the data engines that turn failures into training signal
- inference systems where latency, cost, memory, and reliability shape product quality
- scientific and physical simulation as ground truth for engineering agents
- operational ontologies — typed objects, actions, and constraints as the layer that makes agent behavior verifiable

I try to make the work tangible: small public artifacts, explicit limitations, runnable tests, and writing that separates what is measured from what is still a hypothesis. I am based in South Korea, write in English, and enjoy working with international collaborators.

## Current focus

- Building **[LISA — Laboratory for Industrial and Scientific Agents](https://github.com/signalgap9-del/laboratory-for-industrial-and-scientific-agents)**, an open research lab and verification control plane for AI agents in science and engineering: the solver proposes, independent verifiers decide, evidence is replayable, and verified outcomes become post-training signal.
- Curating **[awesome-applied-ai-agents](https://github.com/signalgap9-del/awesome-applied-ai-agents)**, a working map across agent harnesses, MCP, post-training, RL/RLVR, evaluation, retrieval, and inference serving.
- Studying how compiler-like feedback loops transfer from software agents into engineering design, scientific computing, and physical simulation.
- Applying this stack toward semiconductor equipment manufacturing: agents operating engineering software and equipment data, grounded in operational ontologies rather than free-form retrieval.
- Mapping how US, European, and Chinese AI organizations frame agentic RL, evaluation, data engines, and deployment infrastructure — then turning those ecosystem signals into concrete build plans.

## Selected public artifacts

- **[LISA](https://github.com/signalgap9-del/laboratory-for-industrial-and-scientific-agents)** — Laboratory for Industrial and Scientific Agents: open control plane for domain-specialized agents: independent verifiers decide correctness (never the solver), evidence is hash-pinned and replayable, and verified outcomes feed a post-training loop.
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

[Portfolio](https://signalgap9-del.github.io) · [Writing](https://signalgap9-del.github.io/writing/) · [LinkedIn](https://www.linkedin.com/in/yunseop-im-207a7215a/)

*꾸준히 만들고, 검증하고, 공개합니다.*
