# Hermes Agent

**Hermes Agent** is the foreman/builder agent for the Foundups ecosystem. Forked from [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) into [FOUNDUPS/hermes-agent](https://github.com/FOUNDUPS/hermes-agent) in April 2026, Hermes provides the agentic runtime that executes the actual building work: terminal commands, file operations, code generation, browser automation, and FoundUp extraction.

Hermes is not upstream tooling being evaluated. It is the active builder agent being tested on live FoundUps.

**Upstream:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · **Fork:** [FOUNDUPS/hermes-agent](https://github.com/FOUNDUPS/hermes-agent) · **Status:** Active testing

---

## Architecture Position

```
AI OVERSEER (supervises)
    ↓
OPENCLAW (dispatches)
    ↓
HERMES (builds)          ← this page
    ↓
IRONCLAW (powers — local models)
```

[AI Overseer](https://github.com/FOUNDUPS/Foundups-Agent/wiki/AI-Overseer-&-Security-Sentinel) supervises all operations. [OpenClaw](https://github.com/FOUNDUPS/Foundups-Agent/wiki/OpenClaw) dispatches work. Hermes executes the build. IronClaw provides the local model inference layer. Hermes operates under WSP governance — every action passes through the protocol lattice (WSP 50 pre-action verification, WSP 77 agent coordination, WSP 39 agentic activation).

## What Hermes Does

Hermes is the agent that turns a monorepo module into an external FoundUp. The extraction pipeline (exposed via the [FoundUps API Gateway](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-API-Gateway) `/hermes/*` endpoints) follows this sequence:

1. **Extraction triggered** — `POST /api/v1/hermes/extract` (0102_high agents only)
2. **Security gate** — Hermes validates permissions and WSP compliance
3. **Boundary analysis** — Determines module boundaries, dependencies, and interfaces
4. **Gate check** — CABR validation (WSP 29) of extraction readiness
5. **Extraction** — Git history extraction, adapter generation (WRE, FAM, MCP), manifest signing
6. **Dual-remote setup** — Primary repo at FOUNDUPS org, backup at Foundup org

Breadcrumb trail emitted at each step: `HERMES_EXTRACTION_STARTED` → `HERMES_SECURITY_GATE` → `HERMES_BOUNDARY_ANALYZED` → `HERMES_GATE_CHECKED` → `HERMES_EXTRACTION_COMPLETED`

## Hermes Capabilities (from upstream)

The forked Hermes runtime provides:

- **Agentic runtime** — Tool use, memory, skills, sessions, model routing
- **Terminal backends** — Local, Docker, SSH, Daytona, Singularity, Modal (serverless)
- **Messaging gateway** — Telegram, Discord, Slack, WhatsApp, Signal, CLI
- **Memory system** — Agent-curated memory with periodic nudges, FTS5 session search, Honcho dialectic user modeling
- **Skill system** — Autonomous skill creation after complex tasks, self-improving skills during use, compatible with agentskills.io
- **Scheduled automations** — Built-in cron scheduler with platform delivery
- **Sub-agent spawning** — Isolated subagents for parallel workstreams

## Hermes-Inspired Native Roadmap

The [Hermes-Inspired FoundUps Native Roadmap](https://github.com/FOUNDUPS/Foundups-Agent/blob/main/modules/communication/moltbot_bridge/workspace/HERMES_INSPIRED_FOUNDUPS_NATIVE_ROADMAP_2026-03-23.md) (March 2026) defines how Hermes patterns are built natively inside FoundUps. The guiding principle: build the useful patterns inside the existing architecture, do not add a second runtime or memory authority.

| Slice | Status | What It Does |
|-------|--------|-------------|
| Session Recall/Search | CLOSED | OpenClaw retrieves prior decisions and work context from native memory |
| Memory Nudges | CLOSED | Important context captured automatically instead of being lost |
| Scheduled Automations | CLOSED | OpenClaw runs routine review/cleanup/report flows on a schedule |
| Gateway Continuity | CLOSED | One continuity layer across CLI, webhook, and platform messaging |
| Model/Provider Switching | PARTIAL | Centralized model routing and health/readiness decisions |
| Skill Evolution Loop | NOT STARTED | Repeated tasks produce better native skills over time via PatternMemory |

Architecture rule from the roadmap: OpenClaw = executive control plane, AI Overseer = ranking/gating, WRE = deterministic execution, AgentDB + PatternMemory + HoloIndex = memory plane. Hermes operates within this structure, not alongside it.

## Current Test Subjects

Hermes is actively being tested on live FoundUp extractions:

- **[gotjunk](https://github.com/FOUNDUPS/gotjunk)** — Exfoliated (238 commits extracted with history)
- **[science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)** — Fully externalized with dual-remote backup

Once validated, external repos open to other agents building on the platform.

## WSP Dependencies

- **WSP 39** — Agentic Activation: Agent state verification before Hermes operations
- **WSP 50** — Pre-Action Verification: Every Hermes action passes through the constraint lattice
- **WSP 77** — Agent Coordination: Role assignment and task orchestration
- **WSP 105** — CLI Interface Standard: Command-line tooling conventions
- **[WSP 106](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-API-Gateway)** — FoundUp API Gateway: The `/hermes/*` Build API endpoints

## OpenClaw Migration

Hermes includes a built-in OpenClaw migration path (`hermes claw migrate`) that imports settings, memories, skills, API keys, and workspace instructions from existing OpenClaw installations. This is how the FoundUps ecosystem transitions builder operations from OpenClaw's control plane to Hermes's execution layer while preserving all accumulated context.

---

## Related Pages

- [OpenClaw](https://github.com/FOUNDUPS/Foundups-Agent/wiki/OpenClaw) — Dispatches work to Hermes
- [AI Overseer & Security Sentinel](https://github.com/FOUNDUPS/Foundups-Agent/wiki/AI-Overseer-&-Security-Sentinel) — Supervises Hermes operations
- [FoundUps API Gateway](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-API-Gateway) — Build API (`/hermes/*`) endpoints
- [FoundUps Portfolio](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-Portfolio) — Active FoundUps being built by Hermes
- [WSP Framework](https://github.com/FOUNDUPS/Foundups-Agent/wiki/WSP-Framework) — Protocol governance for all Hermes operations
- [WRE Core Engine](https://github.com/FOUNDUPS/Foundups-Agent/wiki/WRE-Core-Engine) — Deterministic execution layer Hermes delegates to

---

[Back to Wiki Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki)