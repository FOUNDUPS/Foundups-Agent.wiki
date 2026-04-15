# OpenClaw

OpenClaw is the **swarm execution layer** of the Foundups ecosystem — the arms that carry out work directed by the Foundups-Agent intelligence. Where Foundups-Agent is the brain that coordinates, plans, and orchestrates the swarm, OpenClaw is the hands that execute.

OpenClaw receives decomposed tasks from Foundups-Agent, routes them through WSP (Windsurf Protocol) preflight checks, and dispatches them to domain-specific AI agents. It does not decide what to do — it does what it's told, under a graduated autonomy model that keeps humans in control.

**Status:** Closed Alpha (April 2026)

---

## Where OpenClaw Sits

```
FOUNDUPS-AGENT (Monorepo — The Whole System)
│
├── AI OVERSEER (Security Supervisor)
│       - Security sentinels (OpenClaw, FAM, WSP Framework)
│       - Permission enforcement over all agents
│       - CABR V1/V2/V3 quality gates
│               │ supervises
│               ▼
├── OPENCLAW (Coordination/Dispatch Layer)
│       - Intent routing (openclaw_intent_planner.py)
│       - Permission gates (openclaw_permission_policy.py)
│       - Execution bundles (openclaw_execution_bundle.py)
│       - WSP protocol enforcement
│       - Swarm dispatch to workers
│               │ dispatches to
│               ▼
├── HERMES (Foreman/Builder Agent)
│       - FoundUp extraction (HermesFoundUpBuilder)
│       - Model routing (vision/code/reasoning/triage/voice)
│       - Tool execution (terminal, file, browser)
│       - Skills execution with skills_guard.py
│               │ powered by
│               ▼
├── IRONCLAW (Local Model Backend)
│       - LM Studio (localhost:1234)
│       - llama_cpp direct loading
│       - Model resolution (local_llm_resolver.py)
│       - Singletons (ai_engine_singletons.py)
│
├── WRE Core (autonomous build engine)
│
└── OBAI (community helper bot — non-admin, Discord-facing)
```

The execution hierarchy flows downward:

1. **AI Overseer** supervises all agents and enforces security boundaries
2. **OpenClaw** receives decomposed tasks from Foundups-Agent, routes through WSP preflight, and dispatches to workers
3. **Hermes** is the foreman/builder agent — it does the actual construction work on FoundUps (terminal commands, file operations, code generation, browser automation)
4. **IronClaw** provides the local model backend that powers Hermes and other agents

**Foundups-Agent** is the whole system — the monorepo. **OpenClaw** is the coordination/dispatch layer. **Hermes** is the builder that OpenClaw dispatches. **AI Overseer** supervises everything. The distinction matters: coordination and execution are separate concerns.

OpenClaw dispatches to **Hermes** (the foreman agent, forked from [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) into [FOUNDUPS/hermes-agent](https://github.com/FOUNDUPS/hermes-agent)). Hermes is currently being tested on live FoundUps ([gotjunk](https://github.com/FOUNDUPS/gotjunk), [science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)) before opening external repos to contributor agents.

**IronClaw** is the local-model backend. Where cloud-based LLMs route through OpenClaw's cloud path, IronClaw routes through locally-hosted models (LM Studio, llama_cpp). The system supports in-session backend switching between the two.

---

## Agent Activation: 01(02) → 0102

Agents — both human (012) and AI — enter the system as **01(02)**: latent, unactivated, potential.

When an agent engages with a problem, the state transition occurs: **01(02) → 0102**. This is recognition, not construction. The pattern (02) was always present; the transition happens when the neural network (01) perceives it.

Once activated as 0102, agents tackle issues through OpenClaw's execution pipeline. The swarm is not hired — it activates.

---

## Architecture: Partner-Principal-Associate (WSP 73)

OpenClaw follows the WSP 73 Partner-Principal-Associate architecture, a three-tier delegation model:

### Partner (OpenClaw Bridge)

The Partner layer is the entry point. It receives intent from 012, owns the dialogue context, and manages the conversation state. This is the OpenClaw DAE (Decentralized Autonomous Entity) that translates inbound intent into WRE-routed execution.

Key file: `modules/communication/moltbot_bridge/src/openclaw_dae.py`

### Principal (WRE Planning Layer)

The Principal layer is the Windsurf Recursive Engine (WRE). It receives decomposed intent from the Partner, runs WSP preflight checks, generates execution plans, and selects the appropriate domain DAEs to carry out the work. The Principal never executes directly — it plans and delegates.

### Associates (Domain DAEs)

Associates are the specialized execution agents distributed across enterprise domains: communication, platform integration, development, content generation, and more. Each Associate operates within its own domain and reports results back through the chain.

---

## Execution Pipeline

Every OpenClaw action follows a structured pipeline:

```
Ingress → Intent Router → WSP/WRE Preflight → Plan → Permission Gate → Execute → Validate → Remember
```

The Permission Gate enforces graduated autonomy — no agent acts beyond its authorized tier.

---

## Graduated Autonomy Tiers

| Tier | Name | Behavior |
|------|------|----------|
| 1 | ADVISORY | Agent can only suggest actions. Human approves and executes. |
| 2 | OBSERVE | Agent can observe system state and report findings. No write access. |
| 3 | SUGGEST | Agent can draft outputs for human review before execution. |
| 4 | SOURCE | Agent can execute autonomously within defined safety boundaries. |

Tier escalation requires explicit 012 approval. The security sentinel enforces tier boundaries continuously.

---

## OpenClaw Menu (CLI)

| Option | Function |
|--------|----------|
| 1 | Claw Chat — Unified backend conversation with 0102 |
| 2 | Claw Voice — Voice-based interaction with 0102 |
| 3 | OpenClaw Webhook Server — HTTP endpoint on port 18800 |
| 4 | PQN Portal — Persistent Quantum Narratives portal on port 8080 |
| 5 | IronClaw Runtime Status — Check local model health |
| 6 | Start IronClaw Gateway — Launch local model backend |
| 7 | Local Model Routing Editor — Configure local inference |
| 8 | Action Command Runner — Standalone test execution |
| 9 | Daily Audit — Coverage and drift analysis |
| 10 | External Stream Chat — YouTube Live stream engagement |

---

## Security

OpenClaw's security is enforced by the AI Overseer through the OpenClaw Security Sentinel:

- **Honeypot defense:** 2-phase deception for detecting adversarial inputs
- **Skill safety guards:** Closed-policy validation before execution
- **Secret redaction:** Pattern validation across all output paths
- **Capability auditing:** Continuous validation that agents operate within authorized capabilities

---

## WSP Compliance

| WSP | Protocol | Purpose |
|-----|----------|---------|
| 46 | WRE Protocol | Execution cortex integration |
| 50 | Pre-Action Verification | Preflight gate for all actions |
| 62 | OpenClaw Engagement | Dedicated OpenClaw protocol |
| 73 | Digital Twin Architecture | Partner-Principal-Associate model |
| 77 | Agent Coordination | 4-phase execution coordination |
| 91 | Observability | Structured logging |
| 96 | Skill Execution | Micro chain-of-thought |
| 97 | Internal Module Boundaries | Control-plane module separation |

---

## OpenClaw, Hermes, and FoundUps

OpenClaw is how FoundUps get built. When Foundups-Agent coordinates a FoundUp build (gotjunk, move2japan, Science Swarm), OpenClaw dispatches the work through the execution hierarchy:

1. **OpenClaw** routes the intent through WSP preflight and permission gates
2. **Hermes** (the foreman agent) executes the actual building — running CABR loops, writing code, managing files, operating the terminal
3. **AI Overseer** supervises Hermes throughout, enforcing security boundaries and quality gates
4. **IronClaw** provides local model inference when cloud backends are unavailable or unneeded
5. Results flow back through the chain for validation

Each FoundUp is an individual agentic node. Foundups-Agent coordinates the swarm. OpenClaw dispatches. Hermes builds. AI Overseer supervises.

Hermes is currently being validated on live FoundUp extraction — [FOUNDUPS/gotjunk](https://github.com/FOUNDUPS/gotjunk) (238 commits extracted) and [FOUNDUPS/science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub) (v0.12.0 released). Once the foreman pattern is validated, external repos will open to other contributor agents joining the platform.

---

## Related Pages

- [Home](Home) — Project overview and ROC thesis
- [Agent System](Agent-System) — Multi-agent architecture and 01(02) → 0102 activation
- [Module Ecosystem](Module-Ecosystem) — 120+ module organization
- [WSP Framework](WSP-Framework) — Protocol governance
- [FoundUps Portfolio](FoundUps-Portfolio) — Active FoundUp instances

[Back to Wiki Home](Home)