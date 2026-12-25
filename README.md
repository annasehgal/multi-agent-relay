# Agent Relay

*I got frustrated with single-agent workflows. Why not make multiple agents and models work together?*

An experimental, local-first system for heterogeneous AI agent orchestration, inference routing, persistent execution state, and reliable task continuation across local and cloud environments.

## Motivation

This project started with a simple frustration: I was working on a personal software project using Codex when I reached my usage limit.

The task was unfinished, other coding agents and local models were available, but continuing the workflow required manually transferring context and reconstructing execution state.

Why should a workflow depend entirely on the availability of a single agent or model?

This also connects to my interest in local inference, resource-constrained computing, and the limitations of running language models on consumer hardware.

Agent Relay is a personal experiment exploring whether different agents, models, and inference environments can complement each other within a reliable execution system.

## Project Status

Early-stage experimental project.

The architecture, integrations, and capabilities described below are proposed rather than fully implemented.

The initial objective is to solve a practical problem in my own development workflow. Where it goes from there, we'll see.

## Core Objectives

- Coordinate heterogeneous AI agents.
- Support local and cloud-based inference.
- Route tasks according to model capabilities and available resources.
- Preserve execution state independently of individual agents.
- Enable structured context transfer.
- Recover from interrupted workflows.
- Support sequential and concurrent task execution.
- Verify outputs and prevent errors from propagating.
- Evaluate performance, reliability, and computational overhead.

## System Architecture

```mermaid
flowchart TD
    U[User Request] --> O[Orchestrator]
    O --> P[Task Planner]
    P --> R[Resource-Aware Router]

    R --> A[Agent Execution]
    R --> I[Model Inference]

    A --> C[Codex]
    A --> OC[OpenCode]
    A --> OA[Other Agents]

    I --> L[Local Inference]
    I --> CL[Cloud Inference]

    L --> OL[Ollama]
    CL --> API[Model APIs]

    C --> S[Shared State]
    OC --> S
    OA --> S
    OL --> S
    API --> S

    S --> V[Verification Layer]
    V --> D{Validation Passed?}
    D -->|Yes| F[Final Result]
    D -->|No| O

    M[Resource Monitor] -.-> R
    H[Human Approval] -.-> O
```

## System Components

| Component | Responsibility |
|---|---|
| Orchestrator | Coordinate overall workflow execution |
| Task Planner | Decompose requests into executable tasks |
| Agent Registry | Track supported agents and capabilities |
| Agent Adapters | Provide interfaces to different agent harnesses |
| Model Registry | Track models, providers, and inference capabilities |
| Inference Router | Select appropriate inference backends |
| Scheduler | Manage task dependencies and resource availability |
| State Manager | Preserve checkpoints and execution progress |
| Context Manager | Prepare and transfer relevant context |
| Resource Monitor | Monitor computational resources and budgets |
| Verification Layer | Validate outputs through tests and review |
| Observability Layer | Record execution events, metrics, and failures |

## Execution Modes

### 1. Single-Agent Execution

Execute a task using one agent while maintaining persistent external state.

### 2. Sequential Multi-Agent Execution

Allow different agents to perform successive stages of a workflow.

```mermaid
flowchart LR
    A[Planning Agent] --> B[Implementation Agent]
    B --> C[Testing Agent]
    C --> D[Review Agent]
    D --> E[Final Result]
```

### 3. Parallel Multi-Agent Execution

Distribute independent tasks across multiple agents using isolated execution environments.

```mermaid
flowchart TD
    A[Task Planner] --> B[Task A]
    A --> C[Task B]
    A --> D[Task C]

    B --> E[Agent 1]
    C --> F[Agent 2]
    D --> G[Agent 3]

    E --> H[Integration]
    F --> H
    G --> H

    H --> I[Verification]
```

### 4. Hybrid Inference

Distribute inference requests across local and cloud models according to task complexity, privacy requirements, context size, latency, and resource availability.

```mermaid
flowchart TD
    A[Inference Request] --> B[Inference Router]
    B --> C{Routing Decision}

    C -->|Local execution| D[Local Model]
    C -->|Cloud execution| E[Cloud Model]

    D --> F[Output Validation]
    E --> F

    F --> G[Result]
```

### 5. Agent Failover

Preserve execution state when an agent becomes unavailable and allow another authorized agent to continue.

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant A as Agent A
    participant S as State Store
    participant B as Agent B
    participant V as Verifier

    U->>O: Submit task
    O->>A: Execute task
    A->>S: Save checkpoint
    A-->>O: Execution interrupted
    O->>S: Retrieve task state
    O->>B: Transfer context and resume
    B->>S: Save updated state
    B->>V: Submit result
    V-->>O: Validation result
    O-->>U: Final output
```

## Planned Integrations

### Agent Harnesses

- [ ] OpenAI Codex
- [ ] OpenCode
- [ ] Qwen Code
- [ ] GitHub Copilot, where supported
- [ ] Claude Code, where supported
- [ ] Other compatible agent interfaces

### Inference Backends

- [ ] Ollama
- [ ] llama.cpp
- [ ] MLX
- [ ] OpenAI-compatible APIs
- [ ] Other supported cloud inference providers

### Model Families

- [ ] Qwen
- [ ] GPT-OSS
- [ ] DeepSeek
- [ ] Other compatible open-weight models
- [ ] Supported proprietary models

Integration availability will depend on supported interfaces, authentication, hardware compatibility, and provider policies.

## Inference and Resource Management

Explore routing decisions based on:

- Model size and quantization.
- Available RAM and GPU memory.
- Context-window requirements.
- Prompt and generation token consumption.
- Inference latency.
- Time to first token.
- Generation throughput.
- Model loading and unloading overhead.
- Thermal constraints.
- Network availability.
- API costs and authorized usage budgets.
- Task complexity.
- Tool-calling reliability.
- Privacy requirements.

The goal is not to train a new foundation model, but to explore how existing models and execution environments can be coordinated efficiently.

## Reliability and Fault Tolerance

Potential failure scenarios include:

- Agent execution interruption.
- Provider rate limits.
- Network failure.
- Context-window exhaustion.
- Invalid tool calls.
- Local memory exhaustion.
- Incomplete file modifications.
- Conflicting concurrent changes.
- Failed tests.
- Incorrect or inconsistent outputs.

Planned recovery mechanisms:

- Persistent checkpoints.
- Structured handoff documents.
- Configurable retry limits.
- Authorized fallback routing.
- Task cancellation and timeout handling.
- Git-based rollback.
- Isolated execution environments.
- Independent verification.
- Human approval for sensitive operations.

## Roadmap

### Phase 0 — Baseline Experiments

- [ ] Document existing coding-agent workflows.
- [ ] Compare manual agent handoffs.
- [ ] Evaluate local inference on Apple Silicon.
- [ ] Identify context-transfer limitations.
- [ ] Establish baseline measurements.

### Phase 1 — Minimum Viable Relay

- [ ] Define a standardized task and handoff schema.
- [ ] Implement a persistent task queue.
- [ ] Capture repository state.
- [ ] Generate context packages.
- [ ] Support manual agent switching.
- [ ] Record execution logs.
- [ ] Run verification checks.

### Phase 2 — Inference Routing

- [ ] Implement a common inference interface.
- [ ] Connect Ollama as a local backend.
- [ ] Support an authorized cloud inference backend.
- [ ] Implement model configuration.
- [ ] Record latency and token usage.
- [ ] Introduce basic capability-aware routing.

### Phase 3 — Automated Agent Handoffs

- [ ] Implement agent adapters.
- [ ] Detect execution interruptions.
- [ ] Save persistent checkpoints.
- [ ] Transfer structured context.
- [ ] Implement configurable retries.
- [ ] Support authorized agent failover.

### Phase 4 — Concurrent Execution

- [ ] Represent task dependencies.
- [ ] Implement task scheduling.
- [ ] Support isolated Git worktrees.
- [ ] Execute independent tasks concurrently.
- [ ] Detect conflicts.
- [ ] Integrate and verify results.

### Phase 5 — Resource-Aware Scheduling

- [ ] Monitor memory utilization.
- [ ] Monitor inference performance.
- [ ] Track computational and financial budgets.
- [ ] Evaluate context requirements.
- [ ] Explore dynamic routing strategies.
- [ ] Compare local and cloud execution.

### Phase 6 — Evaluation

- [ ] Develop reproducible benchmark tasks.
- [ ] Compare single-agent and multi-agent workflows.
- [ ] Compare different inference backends.
- [ ] Evaluate context-transfer strategies.
- [ ] Introduce controlled failure injection.
- [ ] Measure reliability and recovery overhead.
- [ ] Document limitations and experimental results.

## Evaluation Metrics

| Category | Metrics |
|---|---|
| Correctness | Task completion rate, test pass rate, regression rate |
| Reliability | Failure rate, recovery success rate, retry count |
| Context | Context size, token consumption, information preservation |
| Inference | Latency, time to first token, tokens per second |
| Resources | Memory usage, CPU/GPU utilization, thermal behavior |
| Coordination | Handoff latency, scheduling overhead, merge conflicts |
| Economics | API cost, computational overhead, cost per successful task |

## Potential Research Questions

- How reliably can heterogeneous agents resume interrupted tasks?
- What is the minimum context required for successful handoffs?
- How does the agent harness affect model performance?
- When does multi-agent execution outperform single-agent execution?
- Can smaller local models handle selected workflow stages effectively?
- How does resource-aware routing affect inference performance?
- What verification mechanisms reduce error propagation?
- What are the trade-offs between local, cloud, and hybrid execution?

## Security and Privacy

- Local-first state storage.
- Explicit permissions and human approval.
- No credentials committed to version control.
- No automatic transfer of sensitive session histories.
- Configurable execution and spending limits.
- Isolated agent execution where possible.
- Respect provider usage limits and supported interfaces.
- Bounded retries and cancellation controls.
- Validation of agent-generated changes.

## Non-Goals

- Training a new foundation model.
- Circumventing provider usage limits.
- Replacing existing inference engines.
- Building a fully autonomous software engineer.
- Supporting every available model or agent immediately.


## Project
```bash
agent-relay/
├── README.md
├── LICENSE
├── AGENTS.md
├── ROADMAP.md
├── pyproject.toml
├── .gitignore
├── configs/
│   ├── agents.yaml
│   ├── models.yaml
│   └── routing.yaml
├── src/
│   └── agent_relay/
│       ├── cli.py
│       ├── orchestrator/
│       ├── agents/
│       ├── inference/
│       ├── scheduler/
│       ├── context/
│       ├── state/
│       ├── resources/
│       ├── verification/
│       └── observability/
├── tests/
├── benchmarks/
│   ├── inference/
│   ├── handoffs/
│   └── reliability/
├── experiments/
├── examples/
└── docs/
```

## Iteration plan - depending on how much time I get

v0.1
Agent handoffs
Continue unfinished work across agents.

v0.2
Hybrid inference
Coordinate local and cloud models.

v0.3
Multi-agent execution
Schedule independent tasks concurrently.

v0.4
Fault tolerance
Recover from interrupted execution.

v0.5
Resource-aware orchestration
Account for memory, latency, context and cost.

Future
Edge and distributed AI
Explore execution under constrained computational resources.

## License

Apache License 2.0.

## Related Work & Research Inspiration

This project explores the intersection of heterogeneous agent orchestration, inference routing, resource-aware scheduling, and reliable execution.

The following research and existing systems provide relevant background and inspiration:

### Research

- [Next-Concept Modeling (NCM) — Stanford Hazy Research](https://hazyresearch.stanford.edu/blog/2026-10-12-ncm) — Explores parallel generation through hierarchical concept representations. Relevant to understanding inference efficiency and parallelism at the model level.

- [Smoothie — Stanford Hazy Research](https://hazyresearch.stanford.edu/blog/2024-12-10-smoothie) — Explores label-free inference-time LLM routing and output selection across multiple models.

- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) — Explores collaborative workflows involving multiple conversational agents.

- [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176) — Investigates cost-aware strategies for selecting and combining language models.

- [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/abs/2406.18665) — Investigates routing between language models based on performance and cost trade-offs.

### Existing Systems

- [LangGraph](https://github.com/langchain-ai/langgraph) — Stateful agent orchestration and checkpointing.
- [LiteLLM](https://github.com/BerriAI/litellm) — Unified model interfaces, routing, and fallback mechanisms.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) — Software engineering agent infrastructure.
- [Temporal](https://temporal.io/) — Durable workflow execution and failure recovery.
- [Ray](https://github.com/ray-project/ray) — Distributed execution and resource scheduling.
- [Ollama](https://github.com/ollama/ollama) — Local model inference.
- [vLLM](https://github.com/vllm-project/vllm) — High-throughput language model inference and serving.
- [MLX](https://github.com/ml-explore/mlx) — Machine learning framework optimized for Apple Silicon.

### Relationship to This Project

Rather than proposing a new model architecture or replacing existing inference engines, this project explores how heterogeneous agents and inference backends can be coordinated while preserving execution state, accounting for resource constraints, and maintaining reliable task continuation.

This is an exploratory personal engineering project. No research novelty or performance improvements are claimed at this stage.

This section will evolve as I review additional literature, investigate existing implementations, and conduct experiments.
