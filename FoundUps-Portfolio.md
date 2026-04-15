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

## Active FoundUps (In Monorepo)

These FoundUps exist as subdirectories within `modules/foundups/` in the [Foundups-Agent repository](https://github.com/FOUNDUPS/Foundups-Agent):

### gotjunk

- **Path**: `modules/foundups/gotjunk/`
- **External Repo**: [FOUNDUPS/gotjunk](https://github.com/FOUNDUPS/gotjunk)
- **Status**: Exfoliating (extraction in progress)
- **Description**: Junk removal and recycling FoundUp. The most mature instance — the first to complete the full incubation-to-independence pipeline. External repo created April 2026; history extraction via `git filter-repo` in progress.
- **Last Updated**: April 2026

### move2japan

- **Path**: `modules/foundups/move2japan/`
- **External Repo**: _pending extraction_
- **Status**: Incubating
- **Description**: Relocation assistance FoundUp for people moving to Japan. Handles the complex logistics of international relocation using AI-coordinated workflows.
- **Last Updated**: March 2026

### pqn_swarm_hub

- **Path**: `modules/foundups/pqn_swarm_hub/`
- **External Repo**: [FOUNDUPS/science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)
- **Status**: Incubating (Active Development)
- **Description**: PQN (Persistent Quantum Narratives) Swarm Hub — a distributed scientific computation FoundUp. Bridges PQN alignment detection into submission flows. The most recently active module with detector bridge wiring completed March 29, 2026.
- **Last Updated**: March 29, 2026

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

### pfmall

- **Path**: `modules/foundups/pfmall/`
- **External Repo**: _pending extraction_
- **Status**: Active
- **Wiki**: [pfMALL](pfMALL)
- **Description**: Play Foundups Mall — the web portal at foundups.com. Shell runtime that discovers FoundUps from manifest files, builds the browsable catalog, resolves routes to tenant views, and hands off to Discord/GitHub for participation. The front door to the entire ecosystem.
- **Last Updated**: March 2026

---

## Externalized FoundUps

These FoundUps have been exfoliated (spun out) from the monorepo into their own repositories:

### gotjunk

- **Repository**: [FOUNDUPS/gotjunk](https://github.com/FOUNDUPS/gotjunk)
- **Backup**: [Foundup/gotjunk](https://github.com/Foundup/gotjunk)
- **Status**: Exfoliating (repo created, history extraction in progress)
- **Description**: Junk removal and recycling FoundUp. The first FoundUp to complete the full incubation-to-independence pipeline. External repo created April 2026 as the target for `git filter-repo` extraction with full commit history from the monorepo.

### AutoPost

- **Status**: Externalized
- **Description**: Automated social media posting FoundUp. The first successfully exfoliated FoundUp — proof that the incubation-to-independence pipeline works.

### science-swarm-hub

- **Repository**: [FOUNDUPS/science-swarm-hub](https://github.com/FOUNDUPS/science-swarm-hub)
- **Status**: External Reference Repo
- **Description**: External reference repository for distributed scientific computation. Pre-exfoliation prep for future spin-out and contributor onboarding.

---

## External Integrations

These are external open-source projects forked into the FOUNDUPS organization for integration with the FoundUp ecosystem. External agents and swarms use these as upstream tooling.

### hermes-agent

- **Repository**: [FOUNDUPS/hermes-agent](https://github.com/FOUNDUPS/hermes-agent)
- **Upstream**: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **Status**: Forked (April 2026)
- **Description**: Hermes Agent by Nous Research — "The agent that grows with you." Forked into FOUNDUPS as the foundation for agent execution infrastructure. Hermes provides the core agentic runtime (tool use, memory, skills, sessions) that FoundUp swarms can extend. Integration points include OpenClaw swarm coordination, CABR loop execution, and DAE agent orchestration.
- **Integration Status**: Evaluating — mapping Hermes agent capabilities to FoundUp DAE architecture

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