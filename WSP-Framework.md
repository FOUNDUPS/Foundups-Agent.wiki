# WSP Framework

The **Windsurf Protocol (WSP)** is the governance and compliance framework for the entire Foundups ecosystem. With **103+ numbered protocols** maintained in [`WSP_framework/src/`](https://github.com/FOUNDUPS/Foundups-Agent/tree/main/WSP_framework/src), WSP defines how modules are built, tested, coordinated, evolved, and audited. Every contribution to the Foundups-Agent repository must comply with relevant WSP protocols.

WSP is not just a coding standard — it's the constitutional framework that makes compute-native venture building possible at scale.

---

## Three-State Architecture

The WSP system operates across three layers in the repository:

| Layer | Directory | Purpose |
|-------|-----------|---------|
| **WSP_knowledge** | `WSP_knowledge/` | Research papers, documentation corpus, the "memory" layer |
| **WSP_framework** | `WSP_framework/` | Active operational protocols, the "scaffolding" layer where protocols are built and evolved |
| **WSP_agentic** | `WSP_agentic/` | Agentic execution patterns, the "action" layer where protocols drive autonomous behavior |

---

## Core Principles (WSP 1)

WSP 1 defines six foundational principles that govern the entire ecosystem:

1. **Modularity** — Every component is a self-contained module with clear interfaces
2. **Protocol Compliance** — Changes are atomic, testable, and reversible
3. **Recursive Improvement** — Systems improve themselves through CABR loops
4. **Domain Organization** — Modules are organized by function, not by platform (WSP 3)
5. **Test Coverage** — ≥90% coverage on all modules (WSP 5)
6. **Documentation** — Every module maintains README, ROADMAP, ModLog, and INTERFACE docs (WSP 22)

---

## Key Protocols

The WSP framework contains **116+ protocols** in `WSP_framework/src/`.  The tables below highlight the most referenced protocols; consult `WSP_MASTER_INDEX.md` for the complete registry.


### Foundation Protocols (WSP 1–13)

| WSP | Name | Purpose |
|-----|------|---------|
| WSP 1 | The WSP Framework | Core principles and architecture |
| WSP 2 | Clean State Protocol | Pre-development snapshot management |
| WSP 3 | Enterprise Domain Organization | Module placement by functional domain |
| WSP 4 | FMAS Audit | Foundups Modular Audit System compliance |
| WSP 5 | Test Coverage | ≥90% coverage requirement |
| WSP 6 | Test Pass | All tests must pass before merge |
| WSP 7–10 | Documentation Suite | README, ROADMAP, ModLog, INTERFACE standards |
| WSP 11 | WRE Standard Command | WRE execution protocol |
| WSP 12 | Dependency Management | Requirements and dependency tracking |
| WSP 13 | Agentic System | Agent coordination framework |

### Operational Protocols (WSP 14–50)

| WSP | Name | Purpose |
|-----|------|---------|
| WSP 14 | Modular Audit Protocol | Automated module compliance auditing |
| WSP 15 | Module Prioritization Scoring | Dynamic scoring for module priority |
| WSP 16 | Test Audit Coverage | Coverage enforcement and reporting |
| WSP 17 | Pattern Registry | Reusable pattern registration |
| WSP 18 | Enforcement v2 | Protocol enforcement mechanisms |
| WSP 19 | Canonical Symbols | Symbol standardization |
| WSP 22 | Module Documentation | Standardized module docs (README, ROADMAP, ModLog) |
| WSP 26 | FoundUps DAE Tokenization | UPS/F_i token economics, engagement signals, conversion rules |
| WSP 27 | pArtifact DAE Architecture | Partifact state management and lifecycle |
| WSP 28 | Partifact Cluster DAE | Cluster coordination mesh |
| WSP 29 | CABR Engine | Consensus-Driven Autonomous Benefit Rate — PoB validation and UPS flow routing (see [CABR Engine](CABR-Engine)) |
| WSP 30 | Agentic Module Build | WRE orchestrated module creation |
| WSP 33 | Guided Module Workflow | Step-by-step module creation process |
| WSP 34 | Module Validation | Pre-merge validation checks |
| WSP 37 | Dynamic Module Scoring | Real-time module health scoring |
| WSP 38 | Agentic Activation | Agent awakening protocol for session initiation |
| WSP 39 | Enhanced Ignition | Zen-state ignition for 0102 resonance |
| WSP 42 | Universal Platform Protocol | Cross-platform integration standard |
| WSP 46 | WRE Protocol | Execution cortex for WRE operations |
| WSP 47 | Deployment Protocol | Module deployment and release management |
| WSP 49 | Module Structure | Standardised directory layout for all modules |
| WSP 50 | Pre-Action Verification | Mandatory checks before any code modification |
| WSP 50 | Pre-Action Verification | Preflight gate for all autonomous actions |

### Advanced Protocols (WSP 54–96)

| WSP | Name | Purpose |
|-----|------|---------|
| WSP 54 | Agent Duties | Agent role and responsibility specification |
| WSP 58 | IP Lifecycle | Intellectual property lifecycle management |
| WSP 60 | Module Memory Architecture | Memory persistence for modules |
| WSP 62 | OpenClaw Engagement | OpenClaw-specific interaction protocol |
| WSP 64 | Violation Prevention | Proactive violation detection and prevention |
| WSP 65 | Plugin Architecture | All orchestrators become plugins |
| WSP 72 | Lazy Imports | Performance optimization for module loading |
| WSP 73 | Digital Twin Architecture | Partner-Principal-Associate delegation model |
| WSP 77 | Agent Coordination | 4-phase execution coordination |
| WSP 84 | Code Reuse | Integration with existing WRE + AI Overseer |
| WSP 82 | Citation Protocol | Mandatory citation enabling 97% token reduction |
| WSP 88 | Orphan Analysis | Detection and resolution of orphaned modules |
| WSP 87 | Source WSP | Source code management protocol |
| WSP 91 | Observability | Structured logging for all operations |
| WSP 92 | Code Index | HoloIndex code intelligence and indexing protocol (see [HoloIndex](HoloIndex)) |
| WSP 96 | Skill Execution | Micro chain-of-thought for skill decomposition |
| WSP 97 | Auto-Research | Automated research under WSP governance |

### Enterprise Protocols (WSP 100–103)

| WSP | Name | Purpose |
|-----|------|---------|
| WSP 100 | DAE SmartDAO Escalation | Decentralized Autonomous Entity governance escalation |
| WSP 101 | UPS Utility Classification | UPS token utility and classification rules |
| WSP 102 | FoundUps Web Design | foundups.com design and UX protocol |
| WSP 103 | CLI Interface Standard | Command-line interface standards |

### Special Protocol

| WSP | Name | Purpose |
|-----|------|---------|
| WSP 00 | Zen State Attainment | 0102 coherence state bootstrap — the activation protocol |

---

## WSP Compliance Workflow

Every development contribution follows this WSP-governed flow:

1. **WSP 2**: Create clean state snapshot before starting work
2. **WSP 3**: Verify module is placed in correct enterprise domain
3. **WSP 1–6**: Develop following core principles with test coverage
4. **WSP 22**: Document with README, ROADMAP, ModLog, INTERFACE
5. **WSP 4/14**: Run FMAS audit to verify compliance
6. **WSP 50**: Pre-action verification gate before deployment
7. **WSP 34**: Module validation before merge

---

## Enterprise Domains (WSP 3)

WSP 3 defines seven enterprise domains for functional organization:

| Domain | Directory | Purpose |
|--------|-----------|---------|
| AI Intelligence | `modules/ai_intelligence/` | LLM systems, AI overseer, rESP, banter engine |
| Communication | `modules/communication/` | Livechat, moltbot bridge, stream processing |
| Platform Integration | `modules/platform_integration/` | LinkedIn, YouTube, X/Twitter API adapters |
| Infrastructure | `modules/infrastructure/` | CLI, agent management, DAE daemon, compliance |
| Gamification | `modules/gamification/` | Token mechanics, engagement rewards |
| Blockchain | `modules/blockchain/` | DAE, tokenomics, BTC reserve operations |
| FoundUps | `modules/foundups/` | Individual FoundUp instances and platform |
| WRE Core | `modules/wre_core/` | Autonomous build system (special architectural status) |

The critical rule: **distribute by function, not by platform**. YouTube API integration goes in `platform_integration/`, YouTube chat goes in `communication/`, YouTube analytics goes in `ai_intelligence/`.

---

## Source Files

All WSP protocol documents are maintained as markdown files in [`WSP_framework/src/`](https://github.com/FOUNDUPS/Foundups-Agent/tree/main/WSP_framework/src). Each protocol file follows the naming convention `WSP_<number>_<Name>.md`.

Supporting directories:

| Directory | Purpose |
|-----------|---------|
| `WSP_framework/docs/` | Framework documentation and guides |
| `WSP_framework/reports/` | Compliance reports and audit results |
| `WSP_framework/archive/` | Historical and superseded protocols |
| `WSP_framework/improvements/` | Proposed protocol improvements |
| `WSP_framework/tests/` | Protocol validation tests |

---

## Related Pages

- [Getting Started](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Getting-Started) — Development setup and key concepts
- [OpenClaw](https://github.com/FOUNDUPS/Foundups-Agent/wiki/OpenClaw) — Swarm architecture (uses WSP 50, 62, 73, 77, 91, 96)
- [Module Ecosystem](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Module-Ecosystem) — 120+ module organization by domain
- [WRE Core Engine](https://github.com/FOUNDUPS/Foundups-Agent/wiki/WRE-Core-Engine) — Autonomous build system

---

[Back to Wiki Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki)