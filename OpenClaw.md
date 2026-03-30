# OpenClaw

OpenClaw is the swarm intelligence layer of the Foundups ecosystem — the interface through which 012 (human stakeholders) direct compute toward problems and 0102 (AI agents) solve them using coordinated multi-agent swarms. OpenClaw is referenced across 100+ files in the Foundups-Agent codebase and represents the operational execution layer for the ROC (Return on Compute) thesis.

**Status**: Closed Alpha (March 2026)

---

## Core Concept

The Foundups thesis is simple: **012 points to problems, 0102 solves them with swarms**.

OpenClaw is the mechanism that makes this happen. It receives human intent, routes it through the WSP (Windsurf Protocol) framework, decomposes it into executable tasks, and dispatches those tasks to domain-specific AI agents — all under a graduated autonomy model that keeps humans in control.

OpenClaw operates alongside **IronClaw**, its local-model counterpart. Where OpenClaw routes through cloud-based LLMs (Claude, GPT), IronClaw routes through locally-hosted models. The system supports in-session backend switching between the two.

---

## Architecture: Partner-Principal-Associate (WSP 73)

OpenClaw follows the **WSP 73 Partner-Principal-Associate** architecture, a three-tier delegation model:

### Partner (OpenClaw Bridge)
The Partner layer is the entry point. It receives intent from 012, owns the dialogue context, and manages the conversation state. This is the "frontal lobe" of the system — the OpenClaw DAE (Decentralized Autonomous Entity) that translates inbound intent into WRE-routed execution.

**Key file**: `modules/communication/moltbot_bridge/src/openclaw_dae.py`

### Principal (WRE Planning Layer)
The Principal layer is the Windsurf Recursive Engine (WRE). It receives decomposed intent from the Partner, runs WSP preflight checks, generates execution plans, and selects the appropriate domain DAEs to carry out the work. The Principal never executes directly — it plans and delegates.

### Associates (Domain DAEs)
Associates are the specialized execution agents distributed across enterprise domains: communication, platform integration, development, content generation, and more. Each Associate operates within its own domain and reports results back through the chain.

---

## Autonomy Loop

Every OpenClaw action follows a structured execution pipeline:

```
Ingress → Intent Router → WSP/WRE Preflight → Plan → Permission Gate → Execute → Validate → Remember
```

The **Permission Gate** is critical: OpenClaw enforces graduated autonomy through four tiers that determine how much independence an agent has for any given action.

---

## Graduated Autonomy Tiers

OpenClaw implements a four-tier autonomy model (defined in the OpenClaw Security Audit):

| Tier | Name | Behavior |
|------|------|----------|
| 1 | **ADVISORY** | Agent can only suggest actions. Human must approve and execute. |
| 2 | **OBSERVE** | Agent can observe system state and report findings. No write access. |
| 3 | **SUGGEST** | Agent can draft outputs (posts, code, messages) for human review before execution. |
| 4 | **SOURCE** | Agent can execute autonomously within defined safety boundaries. Full write access with audit trail. |

Tier escalation requires explicit 012 approval. The security sentinel (`modules/ai_intelligence/ai_overseer/src/openclaw_security_sentinel.py`) runs continuous safety scans with TTL-bounded caching to ensure agents operate within their authorized tier.

---

## OpenClaw Menu (CLI)

The OpenClaw CLI menu (`modules/infrastructure/cli/src/openclaw_menu.py`) provides the primary interface:

| Option | Function |
|--------|----------|
| 1 | **Claw Chat** — Unified backend conversation with 0102 |
| 2 | **Claw Voice** — Voice-based interaction with 0102 |
| 3 | **OpenClaw Webhook Server** — HTTP endpoint on port 18800 for external integrations |
| 4 | **PQN Portal** — Persistent Quantum Narratives portal on port 8080 |
| 5 | **IronClaw Runtime Status** — Check local model availability and health |
| 6 | **Start IronClaw Gateway** — Launch the local model backend |
| 7 | **Local Model Routing Editor** — Configure model routing for local inference |
| 8 | **Action Command Runner** — Standalone test execution for individual actions |
| 9 | **Daily Audit** — Coverage and drift analysis for OpenClaw/IronClaw |
| 10 | **External Stream Chat** — Engage in any YouTube Live stream |

---

## Security Architecture

OpenClaw's security model is enforced by the **AI Overseer** module through the OpenClaw Security Sentinel:

**Honeypot defense**: 2-phase deception operational for detecting adversarial inputs.

**Skill safety guards**: All skills are validated against a closed policy before execution. The sentinel checks for open ports, risky bindings, and unauthorized capability escalation.

**Secret redaction**: Patterns are validated across all output paths to prevent credential leakage.

**Capability auditing**: The capability audit system (`modules/communication/moltbot_bridge/src/openclaw_capability_audit.py`) continuously validates that OpenClaw menu options match actual system capabilities.

---

## WSP Compliance

OpenClaw operates under multiple WSP protocols:

| WSP | Protocol | Purpose |
|-----|----------|---------|
| WSP 46 | WRE Protocol | Execution cortex integration |
| WSP 50 | Pre-Action Verification | Preflight gate for all actions |
| WSP 62 | OpenClaw Engagement | Dedicated OpenClaw protocol (separate file) |
| WSP 72 | Lazy Imports | Performance optimization for module loading |
| WSP 73 | Digital Twin Architecture | Partner-Principal-Associate delegation model |
| WSP 77 | Agent Coordination | 4-phase execution coordination |
| WSP 84 | Code Reuse | Integration with existing WRE + AI Overseer |
| WSP 91 | Observability | Structured logging for all OpenClaw actions |
| WSP 96 | Skill Execution | Micro chain-of-thought for skill decomposition |

---

## OpenClaw and FoundUps

OpenClaw is how FoundUps actually get built. When a 012 launches a FoundUp (e.g., gotjunk, move2japan), OpenClaw is the execution layer that:

1. **Spawns the FoundUp instance** via `FoundUpSpawner` in `modules/foundups/src/foundup_spawner.py`
2. **Runs the CABR loop** — Continuous Autonomous Build & Repair cycles that keep the FoundUp evolving
3. **Coordinates swarm agents** across platform integration, communication, AI intelligence, and infrastructure domains
4. **Enforces the Permission Gate** — ensuring no autonomous action exceeds the 012's authorized tier

Each FoundUp is an individual agentic node that implements the CABR protocol. OpenClaw is what makes it autonomous — the swarm that runs the show.

---

## Related Pages

- [Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki) — Project overview and ROC thesis
- [Agent System](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Agent-System) — Multi-agent architecture
- [Module Ecosystem](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Module-Ecosystem) — 120+ module organization
- [WSP Framework](https://github.com/FOUNDUPS/Foundups-Agent/wiki/WSP-Framework) — Protocol governance
- [FoundUps Portfolio](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-Portfolio) — Active FoundUp instances

---

[Back to Wiki Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki)