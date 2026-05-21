# FoundUps Portfolio

FoundUps are compute-native ventures — the startup replacement for the 99%. Each FoundUp is an individual agentic node that implements the CABR (Continuous Autonomous Build & Repair) protocol, running autonomously via OpenClaw swarms. Unlike traditional startups that require capital (ROI), FoundUps require only compute (ROC).

This page tracks every FoundUp in the ecosystem: active instances in the monorepo, externalized spin-outs, external integrations, and future candidates.

**Ecosystem Status**: Closed Alpha (March 2026)
**Launch Platform**: [foundups.com](https://foundups.com) (litepaper: [foundups.com/litepaper](https://foundups.com/litepaper.html))

---

## How FoundUps Work

Every FoundUp follows the same lifecycle:

1. **012 identifies a problem** — A human operator (012) points compute at a real-world problem
2. **OpenClaw spawns the instance** — `FoundUpSpawner` creates the FoundUp's agentic node in `modules/foundups/`
3. **CABR loop runs** — Continuous Autonomous Build & Repair cycles keep the FoundUp evolving. Each cycle: Calibrate → Act → Build → Repair
4. **Swarms execute** — Domain DAEs (communication, platform, AI, infrastructure) work in coordination via the WSP 73 Partner-Principal-Associate model
5. **Value accrues in UPS** — The FoundUp generates value measured in UPS tokens (1 UPS = 1,000 satoshis), with 80% of net profits reinvested to launch more FoundUps

The key distinction: FoundUps don't have employees, partners, or customers in the traditional sense. They have 012 stakeholders pointing their compute to solve problems.

---

## Repository Architecture

Every FoundUp maintains two repository surfaces:

- **Internal (monorepo)**: `modules/foundups/<name>/` in [Foundups-Agent](https://github.com/FOUNDUPS/Foundups-Agent) — core development, CABR loops, tightly-coupled infrastructure
- **External repo**: `FOUNDUPS/<name>` — the public-facing repository where external agents and contributors join, extracted from the monorepo with full git history via `git filter-repo`

The internal monorepo is the incubator. The external repo is the front door for collaboration. All internal FoundUp modules will be extracted to their own external repos as they mature.

---

## pfMALL is the Interface

**pfMALL is not a FoundUp in the usual sense — it is the interface for the entire ecosystem.** The shell. The discovery and entry surface where everything in FoundUps is found, opened, and navigated.

- **pfMALL = the shell.** Voice-first, swipe-first. Persistent gesture grammar (swipe, tap, double-tap, hold).
- **Every FoundUp = a mode loaded into the shell.** The shell persists; the data, cards, agents, and role permissions swap. VOTE is a mode. GotJunk is a mode. Move2Japan is a mode.
- **One identity, one agent entry point, one gamification layer, one analytics surface** — every FoundUp inherits them.

If [foundups.com](https://foundups.com) is the front door, **pfMALL is the floor you walk on once inside.** See the dedicated [pfMALL](pfMALL) page for the shell architecture, manifest discovery, route resolution, and mode-loading contract.

---

## Active FoundUps (In Monorepo)

These FoundUps exist as subdirectories within `modules/foundups/` in the [Foundups-Agent repository](https://github.com/FOUNDUPS/Foundups-Agent):

### gotjunk

- **Path**: `modules/foundups/gotjunk/`
- **External Repo**: [FOUNDUPS/gotjunk](https://github.com/FOUNDUPS/gotjunk)
- **Backup**: [Foundup/gotjunk](https://github.com/Foundup/gotjunk)
- **Status**: Exfoliated (238 commits) — Hermes test subject
- **Description**: Junk removal and recycling FoundUp. The most mature instance — first to complete the full incubation-to-independence pipeline. 238 commits extracted via `git filter-repo` and synced to both remotes. Currently under Hermes foreman testing before opening to external contributor agents.
- **Last Updated**: April 2026

### move2japan

- **Path**: `modules/foundups/move2japan/`
- **External Repo**: _pending extraction_
- **Status**: Incubating
- **Description**: Relocation assistance FoundUp for people moving to Japan. Handles the complex logistics of international relocation using AI-coordinated workflows.
- **Last Updated**: March 2026

### pqn_swarm_hub

- **Path**: `modules/foundups/pqn_swarm_hub/` (stub — exfoliated)
- **External Repo**: [FOUNDUPS/science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)
- **Backup**: [Foundup/science-swarm-hub](https://github.com/Foundup/science-swarm-hub)
- **Status**: Exfoliated (v0.12.0 released)
- **Description**: PQN (Persistent Quantum Narratives) Swarm Hub — distributed scientific computation FoundUp. PQN work registry, rESP submissions, verification, and contribution measurement. Python package: `pqn_swarm_hub`. Monorepo directory is now a stub that re-exports from the installed package. First fully completed exfoliation with dual-remote (FOUNDUPS + Foundup backup).
- **Last Updated**: April 2026

### pqn_portal

- **Path**: `modules/foundups/pqn_portal/`
- **External Repo**: _pending extraction_
- **Status**: Incubating
- **Description**: Web portal interface for PQN interactions, running on port 8080. Provides a user-facing gateway to the PQN framework.
- **Last Updated**: February 2026

### social_twin

- **Path**: `modules/foundups/social_twin/`
- **External Repo**: _pending extraction_
- **Status**: Incubating
- **Description**: Human-in-the-loop social media twin. Implements the 0102 Digital Human Twin pattern for social platform presence — drafting content, engaging with comments, and managing online identity under 012 approval.
- **Last Updated**: March 2026

### simulator

- **Path**: `modules/foundups/simulator/`
- **External Repo**: _pending extraction_
- **Status**: Active
- **Description**: The Foundups sustainability simulator and DEX (Decentralized Exchange) prototype. Models token economics (UPS, F_i tokens), demurrage mechanics, BTC reserve operations, and multi-agent market dynamics. Used to validate the ROC economic model before deployment.
- **Last Updated**: March 29, 2026

### agent_market

- **Path**: `modules/foundups/agent_market/`
- **External Repo**: _pending extraction_
- **Status**: Active
- **Description**: The FAM (Foundups Agent Manager) daemon and CABR hooks. This is the execution ledger that tracks agent market operations, task assignment, and compute allocation across the ecosystem.
- **Last Updated**: March 2026

### agent

- **Path**: `modules/foundups/agent/`
- **External Repo**: _pending extraction_
- **Status**: Core Infrastructure
- **Description**: Base agent framework used by all FoundUp instances. Provides the foundational agentic capabilities that individual FoundUps extend.
- **Last Updated**: February 2026

### ecosystem_animation

- **Path**: `modules/foundups/ecosystem_animation/`
- **External Repo**: _pending extraction_
- **Status**: Supporting
- **Description**: Visual animation and presentation layer for the FoundUps ecosystem. Used for demos, documentation, and stakeholder communication.
- **Last Updated**: February 2026

### kosei

- **Path**: `modules/foundups/kosei/`
- **External Repo**: _pending extraction_
- **Status**: Scaffold (Phase 0)
- **Description**: Kosei AI Systems — the business layer for AI-powered content automation services. Handles audit funnel, onboarding, client workspace, admin/operator workspace, trial management, and white-label configuration. Kosei is the service orchestration and commercial surface, not the content engine itself.
- **Last Updated**: March 2026

### voteballots (VOTE)

- **Path**: `modules/foundups/voteballots/`
- **External Repo**: _pending extraction_
- **Status**: Design Specification — first applied 3V governance test surface, voice-first / swipe-first mode inside pfMALL
- **Wiki**: [VOTE FoundUp](VOTE-FoundUp)
- **Description**: VOTE is a FoundUp mode inside pfMALL that starts by exposing the funding, attack networks, and evidence trails behind political narratives, using a strict WSP 97 truth boundary of verified, inferred, and unknown. From that truth layer, it adds charter alignment and live mandate signaling so communities can see where candidates, issues, and priorities actually stand. Over time, VOTE becomes governance infrastructure for FoundUp smart DAOs, with blockchain voting verification built on Hermes, OpenClaw, AI Overseer, WRE, and HoloIndex.
- **Last Updated**: April 2026

---

### trade

- **Path**: `modules/foundups/trade/`
- **External Repo**: _pending extraction_
- **Status**: Incubating (Phase 0) — F0_DAE, dry-run only
- **Description**: Autonomous trading intelligence and execution FoundUp. Turns compute into market intelligence, proves edge in hostile meme-launch markets, then expands into ubiquitous autonomous trading. Chain-agnostic, launchpad-agnostic, market-adapter driven. Currently operating under WSP 97 truth boundary with `no_money_mode = True` and `dry_run_mode = True` — no real capital deployment, no actual trades executed.
- **Last Updated**: April 2026

---

### pfmall

- **Path**: `modules/foundups/pfmall/`
- **External Repo**: _pending extraction_
- **Status**: Active
- **Wiki**: [pfMALL](pfMALL)
- **Description**: Play Foundups Mall — **the interface/shell, not a FoundUp itself.** Lives at [foundups.com](https://foundups.com). Shell runtime that discovers FoundUps from manifest files, builds the browsable catalog, resolves routes to tenant views (modes), and hands off to Discord/GitHub for participation. Voice-first, swipe-first; every FoundUp loads as a mode into this persistent shell. See [pfMALL is the Interface](#pfmall-is-the-interface) above.
- **Last Updated**: March 2026

---

## Externalized FoundUps

These FoundUps have been exfoliated (spun out) from the monorepo into their own repositories:

### gotjunk

- **Repository**: [FOUNDUPS/gotjunk](https://github.com/FOUNDUPS/gotjunk)
- **Backup**: [Foundup/gotjunk](https://github.com/Foundup/gotjunk)
- **Status**: Exfoliated (238 commits extracted)
- **Description**: Junk removal and recycling FoundUp. First FoundUp to complete the full incubation-to-independence pipeline via `git filter-repo` extraction with full commit history. 238 commits synced to both FOUNDUPS and Foundup backup. Currently a Hermes builder test subject — validating the foreman pattern before opening to external contributor agents.

### AutoPost

- **Status**: Externalized
- **Description**: Automated social media posting FoundUp. The first successfully exfoliated FoundUp — proof that the incubation-to-independence pipeline works.

### science-swarm-hub

- **Repository**: [FOUNDUPS/science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)
- **Backup**: [Foundup/science-swarm-hub](https://github.com/Foundup/science-swarm-hub)
- **Status**: Exfoliated (v0.12.0 — Standalone release-ready)
- **Monorepo stub**: `modules/foundups/pqn_swarm_hub/`
- **Package**: `pqn_swarm_hub` (Python, MIT license)
- **Description**: Science Swarm Hub FoundUp — PQN work registry, rESP submissions, verification, and contribution measurement. The most complete exfoliation to date: 24 commits, tagged release, dual-remote backup, proper package structure. Currently a Hermes builder test subject.

---

## External Integrations

These are external open-source projects forked into the FOUNDUPS organization as core infrastructure for FoundUp building and execution.

### hermes-agent

- **Repository**: [FOUNDUPS/hermes-agent](https://github.com/FOUNDUPS/hermes-agent)
- **Upstream**: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **Status**: Forked (April 2026) — Active testing
- **Role**: Foreman/builder agent for FoundUp extraction and construction
- **Description**: Hermes Agent is the builder that constructs FoundUps. Forked into FOUNDUPS as the foreman agent — supervised by [AI Overseer](AI-Overseer-&-Security-Sentinel), dispatched by [OpenClaw](OpenClaw), powered by [IronClaw](WRE-Core-Engine) local models. Hermes provides the agentic runtime (tool use, memory, skills, sessions, model routing) that executes the actual building work: terminal commands, file operations, browser automation, code generation. Currently being tested on live FoundUps (gotjunk, science-swarm-hub) before opening external repos to contributor agents.
- **Architecture Position**: OpenClaw dispatches → Hermes builds → AI Overseer supervises
- **Test Subjects**: [FOUNDUPS/gotjunk](https://github.com/FOUNDUPS/gotjunk), [FOUNDUPS/science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)
- **Integration Status**: Active — validating foreman pattern on live FoundUp extraction before enabling external agent onboarding

---

## Future Candidates

These FoundUps are planned but not yet implemented as modules:

### Whack-a-Magot

- **Status**: Future Candidate
- **Description**: Political engagement and civic action FoundUp. Concept stage — pending resource allocation and 012 activation.

---

## Exfoliation Protocol

The process by which a FoundUp graduates from the monorepo to its own independent repository is governed by the **Exfoliation Protocol** (`FOUNDUP_EXFOLIATION_PROTOCOL.md`).

The decision rule is based on:

1. **Maturity**: Has the FoundUp completed at least one full CABR cycle independently?
2. **Domain isolation**: Can the FoundUp operate without tight coupling to monorepo-specific infrastructure?
3. **Contributor readiness**: Is there a contributor onboarding path for external developers?
4. **Economic viability**: Does the FoundUp generate or demonstrate measurable value (even in simulation)?

**gotjunk** is currently the first FoundUp completing exfoliation, with external repo created and history extraction in progress. All remaining monorepo FoundUps will follow the same extraction pipeline.

---

## Extraction Pipeline

The standard process for exfoliating a FoundUp from monorepo to external repo:

1. **Create external repo**: `github.com/FOUNDUPS/<name>`
2. **Create backup**: `github.com/Foundup/<name>`
3. **Extract with history**: `git filter-repo` to isolate the module's subdirectory with full commit history
4. **Push to new repos**: Push extracted history to both FOUNDUPS and Foundup remotes
5. **Update monorepo**: Add adapter docs pointing to the external repo

---

## How to Participate

FoundUps are currently in closed alpha. Participation during alpha:

1. Visit [foundups.com](https://foundups.com) to read the litepaper and understand the model
2. Choose a subscription tier: Free / Starter / Basic / Plus / Pro / Enterprise — each tier allocates different levels of compute to the ecosystem (see [Economic Model](Economic-Model) for pricing)
3. Assign compute to projects: Your subscription purchases compute that gets directed toward specific FoundUps
4. Receive UPS: As FoundUps generate value, participants receive UPS tokens proportional to their compute contribution
5. Reinvestment: 80% of net profits from any FoundUp are reinvested to launch new FoundUps — compound compute

The V3 Engine (Verification → Validation → Valuation) ensures that every FoundUp's value claims are independently verified before tokens are distributed.

---

## Architecture Reference

Each FoundUp instance follows a standard structure:

```
modules/foundups/<foundup_name>/
├── foundup.json          # Instance configuration
├── cabr_loop.py          # Instance-specific CABR execution
├── mod_log.db            # Instance logging
├── assets/               # FoundUp-specific assets
└── README.md             # FoundUp documentation
```

Core infrastructure shared by all FoundUps:
```
modules/foundups/src/
├── foundup_spawner.py    # Creates new FoundUp instances
├── platform_manager.py   # Manages multiple FoundUps
└── runtime_engine.py     # Execution environment
```

---

## Related Pages

- [Home](Home) — Project overview and ROC thesis
- [OpenClaw](OpenClaw) — Swarm execution layer
- [Economic Model](Economic-Model) — UPS tokenomics and ROC economics
- [Phase 3: Economic Integration](Phase-3-Economic-Integration) — Token launch roadmap
- [Module Ecosystem](Module-Ecosystem) — Full module registry