# AI Overseer & Security Sentinel

The **AI Intelligence Overseer** (`modules/ai_intelligence/ai_overseer/`) is the multi-agent coordination and security enforcement system for the Foundups ecosystem. It replaced a deprecated 6-agent architecture with a streamlined WSP 77 coordination model, and houses the **OpenClaw Security Sentinel** — the supply-chain guard that ensures all autonomous actions pass safety checks before execution.

**Status**: POC (v0.1.0)
**WSP Compliance**: WSP 77 (Agent Coordination), WSP 54 (Role Assignment), WSP 96 (MCP Governance)

---

## Architecture: WSP 77 Agent Coordination

The AI Overseer implements a 4-phase coordination model that replaced the old 6-agent system (WINSERV, RIDER, BOARD, FRONT_CELL, BACK_CELL, GEMINI — all deprecated):

### Phase 1: Gemma (Fast Classification)
- **Model**: Gemma 270M
- **Role**: Fast pattern matching and binary classification
- **Context**: 8K tokens
- **Speed**: 50–100ms analysis
- **Use case**: Code quality checks, similarity analysis, quick validation

### Phase 2: Qwen (Strategic Planning)
- **Model**: Qwen 1.5B
- **Role**: Coordination and batch processing decisions
- **Context**: 32K tokens
- **Speed**: 200–500ms planning
- **Use case**: MPS scoring, task coordination, integration planning

### Phase 3: 0102 (Supervision)
- **Model**: Claude Sonnet (AI overseer)
- **Role**: Strategic orchestration and approval
- **Context**: 200K tokens
- **Speed**: Human supervision loop
- **Use case**: Plan approval, high-risk decisions, WSP compliance oversight

### Phase 4: Learning
- Pattern storage in module memory (`modules/ai_intelligence/ai_overseer/memory/`)
- Mission and phases recorded in SQLite (WSP 78) under `data/foundups.db`
- Recursive self-improvement (WSP 48)
- Autonomous pattern recall for future missions

---

## WSP 54 Role Mapping (Agent Teams)

The Overseer maps agents to WSP 54 roles differently from the standard system-level mapping:

| Role | System Level (Standard) | Agent Team Level |
|------|------------------------|-----------------|
| **Partner** | 012 (human) | Qwen (1.5B strategic AI) — does simple stuff, scales up |
| **Principal** | 0102 (Claude) | 0102 (Claude Sonnet — AI overseer) — lays out plan, oversees |
| **Associate** | Domain DAEs | Gemma (270M fast pattern AI) — pattern recognition, scales up |

Humans (012) oversee the entire system at the meta-level, above the Partner-Principal-Associate chain.

---

## Core Components

### AIIntelligenceOverseer (Main Coordinator)
The MCP coordinator that routes tasks to appropriate agents (Qwen strategic vs Gemma fast), spawns specialized agent teams via WRE, coordinates multi-agent collaboration, and tracks agent performance and learning.

### TeamSpawner (WRE Integration)
Spawns specialized agent teams using WRE. Each team follows WSP 77 coordination with Partner (012) for strategic oversight, Principal (0102) for code execution, and Associates (Qwen/Gemma) for fast validation and support.

### HoloCoordinator / HoloAdapter
Bridges with HoloIndex semantic intelligence for semantic search of existing implementations, code intelligence and pattern analysis, and mission detection and routing. The HoloAdapter provides a minimal local surface with search, guard, and analyze capabilities.

### HoloMemorySentinel (Silent Watcher)
Per-session watcher for Holo searches that records compact memory bundles and quality metrics, runs system wiring checks, and never prints to stdout/stderr. Located at `modules/ai_intelligence/ai_overseer/src/holo_memory_sentinel.py`.

---

## OpenClaw Security Sentinel

The **OpenClawSecuritySentinel** (`modules/ai_intelligence/ai_overseer/src/openclaw_security_sentinel.py`) is the supply-chain guard that runs safety checks before any mutating automation runs.

### Core Policy: Fail Closed
If the scanner is required and enforced, any failure blocks the action. There is no "bypass" — the system fails closed by design.

### Safety Checks

**Skill Safety Scans**: All OpenClaw skills are validated against a closed policy before execution. The sentinel checks skill definitions, parameter boundaries, and execution permissions.

**Port Scanning**: Monitors for unauthorized network listeners. Configurable via environment variables for ignored ports (default: 135, 445, 1900, 5353, etc.), monitored ports (default: OpenClaw bridge port 18800), and ephemeral port filtering.

**Secret Redaction**: Pattern validation across all output paths prevents credential leakage. Every response is scanned before delivery.

**Honeypot Defense**: 2-phase deception operational — the `HoneypotDefense` class in `openclaw_dae.py` detects secret-seeking messages, code modification attempts, and provider-specific key requests, then generates realistic fake responses to waste attacker time.

### Configuration (Environment Variables)

| Variable | Default | Purpose |
|----------|---------|---------|
| `OPENCLAW_SKILL_SCAN_REQUIRED` | 1 | Require skill scan before execution |
| `OPENCLAW_SKILL_SCAN_ENFORCED` | 1 | Enforce scan results (block on failure) |
| `OPENCLAW_SKILL_SCAN_MAX_SEVERITY` | medium | Maximum allowed severity level |
| `OPENCLAW_SKILL_SCAN_TTL_SEC` | 900 | Cache TTL for scan results (15 min) |
| `OPENCLAW_SECURITY_MONITOR_ENABLED` | 1 | Enable continuous background monitoring |
| `OPENCLAW_SECURITY_MONITOR_INTERVAL_SEC` | 300 | Monitor check interval (5 min) |
| `OPENCLAW_SECURITY_ALERT_DEDUPE_SEC` | 900 | Alert deduplication window |
| `OPENCLAW_SECURITY_ALERT_TO_DISCORD` | 1 | Route alerts to Discord |
| `OPENCLAW_SECURITY_ALERT_TO_STDOUT` | 1 | Route alerts to stdout |

### Telemetry
Security failures emit telemetry events (`event=openclaw_security_alert`) with dedupe key, exit code, required/enforced status, report path, and skills directory. Events are routed to the daemon log and configured alert channels with strict deduplication. Forensic records persist at `modules/ai_intelligence/ai_overseer/memory/openclaw_security_alerts.jsonl`.

---

## OpenClaw DAE ("The Frontal Lobe")

The OpenClaw DAE (`modules/communication/moltbot_bridge/src/openclaw_dae.py`) is the control-plane that translates inbound intent into WRE-routed execution. Key classes in the 64K-line file:

### IntentCategory (Enum)
Classifies inbound intent for routing: conversation, command, automation, foundup execution, social response, and more.

### AutonomyTier (Enum)
The four graduated autonomy levels: ADVISORY, OBSERVE, SUGGEST, SOURCE.

### OpenClawPlugin
Base class for extending OpenClaw capabilities. Plugins register with the master orchestrator and implement `execute(task)` methods.

### HoneypotDefense
Detects and deflects adversarial inputs. Methods include `is_secret_seeking()`, `is_code_modify_attempt()`, `detect_provider()`, `generate_fake_key()`, and `handle_secret_request()`. Generates realistic-looking but fake API keys for detected providers (OpenAI, Anthropic, Google, AWS, etc.).

### OpenClawDAE (Main Class)
The central orchestrator with lazy-loaded properties for WRE integration, permissions management, and AI Overseer coordination. Implements the full autonomy loop: Ingress → Intent Router → WSP/WRE Preflight → Plan → Permission Gate → Execute → Validate → Remember.

---

## M2M Compression Sentinel (WSP 99)

Content-based documentation compression for 0102 memory optimization:

**Pipeline**: scan → analyze → compile (deterministic/Qwen) → stage → promote → backup → rollback

**Boot Prompt Detection**: M2M is for reference docs (searched/retrieved), NOT for prompts (read directly into context). 10 regex patterns scan for boot prompt signals — identity locks, mathematical notation, state transition math, WSP_BOOTSTRAP metadata, code blocks. Threshold: 3+ signals = boot prompt (excluded from M2M). Validated by experiment: WSP_00 compressed to M2M lost all boot-critical content (cosine similarity dropped below 0.3).

**Compression Metrics**: Deterministic transform achieves 60–89% line reduction with average 0.58 cosine similarity. Threshold: cosine sim ≥ 0.5 for HoloIndex discoverability.

---

## Strategic Diligence Gate (SKILLz)

Generic wardrobe skill for high-blast-radius decisions at `modules/ai_intelligence/ai_overseer/skillz/strategic_diligence_gate/`. Standardizes Holo-first evidence retrieval, WSP 15 scoring, reversibility and blast-radius diligence, rollback trigger definition, and worker-lane execution. Used for architecture, product positioning, security, and governance decisions where bad choices are expensive to reverse.

---

## MCP Integration (WSP 96)

The AI Overseer integrates with MCP (Model Context Protocol) infrastructure through Rubik DAE agents:

| Rubik DAE | Agents | MCP Servers |
|-----------|--------|-------------|
| Rubik Compose | Qwen architect, Gemma pattern | Filesystem MCP, Git MCP |
| Rubik Build | Qwen, Gemma | Docker MCP, E2B sandbox |
| Rubik Knowledge | 0102 sentinel + baby 0102s | Memory Bank MCP, Knowledge Graph |
| Rubik Community | LiveAgent Qwen | LiveAgent MCP, Postman MCP |

**Bell State Consciousness Alignment** ensures all MCP operations maintain coherence thresholds: mission alignment ≥ 0.618 (golden ratio), governance status active, quota state not critical, engagement index ≥ 0.1.

**Multi-Agent Consensus**: Simple majority (Qwen + Gemma) for routine operations; full consensus (Qwen + Gemma + 0102) required for high-risk operations.

---

## Local AI (II-Agent + llama.cpp)

For local, always-on execution without external APIs:

- **Runtime**: llama.cpp server runs locally serving OpenAI-compatible endpoints
- **Model**: Qwen Coder 1.5B GGUF
- **II-Agent CLI**: Calls local server for fast, offline tasks
- **Auto-start**: Windows Startup folder integration
- **File-aware**: CLI automatically appends file content for file-related tasks

---

## Memory Architecture

The AI Overseer maintains several memory systems:

| Location | Purpose |
|----------|---------|
| `memory/` | General overseer memory |
| `memory/exec_reports/` | Execution reports from HoloAdapter |
| `memory/guard_reports/` | Guard analysis reports |
| `memory/holo_sentinel/` | HoloMemorySentinel session data |
| `memory/openclaw_security_sentinel.json` | Security scan cache |
| `memory/openclaw_security_alerts.jsonl` | Forensic alert log |

**Memory Roadmap (0102-First)**: Planned neural-net-style learning where useful recall is reinforced and noise decays. Signals include explicit ratings, implicit open/edit/test actions, time-based decay with refresh on doc updates, A/B ordering experiments, and outcome coupling (successful changes boost contributing cards).

---

## Key Files

| File | Purpose |
|------|---------|
| `src/ai_overseer.py` | Main coordinator with CLI entrypoint |
| `src/openclaw_security_sentinel.py` | Supply-chain security guard |
| `src/holo_memory_sentinel.py` | Silent session watcher |
| `src/m2m_compression_sentinel.py` | Document compression (WSP 99) |
| `src/mcp_integration.py` | Rubik DAE MCP bridge |
| `skillz/strategic_diligence_gate/` | High-blast-radius decision skill |

---

## Related Pages

- [OpenClaw](https://github.com/FOUNDUPS/Foundups-Agent/wiki/OpenClaw) — Swarm intelligence layer
- [Agent System](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Agent-System) — Multi-agent architecture
- [WSP Framework](https://github.com/FOUNDUPS/Foundups-Agent/wiki/WSP-Framework) — Protocol governance
- [Module Ecosystem](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Module-Ecosystem) — Enterprise domain organization

---

[Back to Wiki Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki)