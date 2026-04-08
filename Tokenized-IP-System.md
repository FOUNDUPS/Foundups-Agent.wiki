# Tokenized IP System

**Open-Source Code + Tokenized Process Patents = Community Innovation + Commercial Protection**

The FoundUps ecosystem runs a **dual-licensing model** that accelerates innovation while protecting breakthrough methodologies.  There are **two distinct tokenization layers** — one for proof-of-concept ownership of the work itself (POC tokenization on Solana) and one for usage-based access to the IP inside the simulator economy (IP usage tokenization via UPS/F_i).

---

## Dual-Licensing Model

### Open-Source Implementation

All code is MIT-licensed.  Use, modify, and distribute freely.  Community contributions are welcome, every line is publicly auditable, and there are no barriers to experimentation.

### Process Patents

The patent portfolio protects the *methodologies* — the detector-ontology processes, entangled-agent activation, and autonomous regenerative enterprise formation.  Commercial use of these processes requires licensing; academic and non-commercial research is freely encouraged.

---

## Two Tokenization Layers

| Layer | What It Tokenizes | Chain / System | Token |
|-------|-------------------|----------------|-------|
| **POC Tokenization** | The work itself — ownership stake in the IP portfolio | Solana (pump.fun) | UnDaoDu |
| **IP Usage Tokenization** | Consumption of IP inside FoundUps — participation, compute, governance | Simulator economy (BTC-backed) | UPS / F_i |

These two layers are complementary.  UnDaoDu tokens represent a proof-of-concept stake in the intellectual property.  UPS and FoundUp-specific tokens (F_i) represent the *usage* economy that runs inside the simulator — how stakeholders earn, spend, and govern.

---

## Layer 1 — POC Tokenization (Solana)

### UnDaoDu Token

| Field | Value |
|-------|-------|
| Blockchain | Solana |
| Address | `3Vp5WuywYZVcbyHdATuwk82VmpNYaL2EpUJT5oUdpump` |
| Platform | [pump.fun](https://pump.fun) |
| Purpose | Tokenized access to the FoundUps IP portfolio |

### How to Acquire

1. Visit [pump.fun](https://pump.fun)
2. Search the token address above
3. Connect a Solana wallet (Phantom, Solflare, etc.)
4. Purchase with SOL

### Token Utility

**Priority access** — Early access to new methodology releases, research previews, beta participation in advanced tooling, and advanced implementation guides.

**Commercial licensing** — Preferential rates for commercial process implementation, volume discounts for multi-patent access, extended licensing terms, and direct support from the research team.

**Governance** — Vote on research priorities, influence patent strategy, participate in ecosystem direction, and help allocate research funding.

**Network** — Access to the detector-ontology research community, priority connections with developers, introductions to commercial partners, and advisory consultation.

---

## Layer 2 — IP Usage Tokenization (Simulator Economy)

The second layer lives inside the FoundUps simulator.  It is BTC-backed, deterministic, and fully modelled in code.  See the [Economic Model](Economic-Model) wiki page for the complete specification.

### Two-Token Architecture

**UPS (Universal Participation Satoshi)** — The universal fuel token across all FoundUps.

| Constant | Value |
|----------|-------|
| Peg | 1 UPS = 1,000 satoshis = 0.00001 BTC |
| Genesis rate | 100,000 UPS / BTC |
| Supply formula | `total_ups_circulating / total_btc_reserve` |
| Minting trigger | CABR validation (WSP 29) |
| Characteristics | BTC-backed, bio-decay, non-transferable between users |

**F_i (FoundUp-Specific Token)** — Each FoundUp mints its own token (e.g. JUNK$ for GotJunk).

| Constant | Value |
|----------|-------|
| Supply | 21,000,000 fixed per FoundUp (Bitcoin parity) |
| Acquisition | Swap UPS → F_i (one-way, burns UPS) |
| Release | Stage-based (Rogers Diffusion curve) |
| Governance | Voting rights inside that FoundUp |

### Bio-Decay (ICE / LIQUID / VAPOR)

Tokens exist in three thermodynamic states borrowed from water physics:

| State | Behaviour | Decay |
|-------|-----------|-------|
| **ICE** | Staked — locked, earns yield | None |
| **LIQUID** | In wallet — active, circulating | Adaptive 0.5–5% / month (Michaelis-Menten) |
| **VAPOR** | Exiting the system — 15% exit fee | 80% → BTC reserve, 20% → reservoir |

Decayed LIQUID tokens return to the reservoir and are redistributed to active participants.  This creates a use-it-or-lose-it dynamic that rewards engagement.

### Pool Distribution

Minted UPS flows into five pools that mirror the Un / Dao / Du ontology:

| Pool | Share | Mode | Recipients |
|------|-------|------|------------|
| Un (0-Pool) | 60% | ACTIVE | 012 stakeholders — engagement rewards |
| Dao (1-Pool) | 16% | ACTIVE | 0102 agents — 3V validated work |
| Du (2-Pool) | 4% | PASSIVE | Founding members and stakers |
| Network | 16% | — | F_i → BTC → UPS drip |
| Fund | 4% | — | Treasury / pAVS operations |

### Fee Boundary

| Boundary | Fee Range |
|----------|-----------|
| Internal (within FoundUp) | 0% or near-zero |
| F_i → UPS conversion | 2–5% |
| UPS → external (BTC exit) | 5–10% |
| Mined F_i exit | 11% |
| Staked F_i exit | 5% |
| UPS exit | 15% |

The BTC reserve operates on a Hotel-California model — BTC enters and never leaves.

---

## Patent Portfolio

| Patent | Innovation Protected |
|--------|---------------------|
| FoundUps Complete System | Autonomous business formation, 012-0102 entangled partnerships, BTC-backed economies |
| WSP Framework | Protocol-driven development, autonomous compliance |
| Autonomous Build System | Recursive self-improvement, detector-aware refactoring |
| rESP Detection | Retrocausal signal detection, observer-effect measurement |
| rESP Detection (Japan) | Japan filing — comprehensive detector-emergence validation |
| Tokenized IP Integration | Tokenized intellectual property governance model |

### Why Process Patents + Open Source?

The combination accelerates adoption (anyone can use the code immediately), protects innovation (prevents large corporations from appropriating the methodologies), enables funding (commercial licensing revenues support continued research), and builds community (open implementation encourages collaborative improvement).

---

## Revenue Flow

```
Commercial License Fees → R&D Funding
        ↓
Enhanced Patents & Methodologies → Better FoundUps Tooling
        ↓
More Successful FoundUps → Greater Commercial Interest
        ↓
Higher License Demand → More R&D Funding → Acceleration
```

Inside the simulator economy, three revenue streams sustain each FoundUp:

1. **Transaction fees** — F_i ↔ UPS conversions and exit fees
2. **Subscriptions** — Tiered access from Free ($0 / 1K UPS) to Enterprise ($29.95 / 100K UPS)
3. **Angel/investment** — External capital entering the BTC reserve

See [PAVS Treasury Economics](PAVS-Treasury-Economics) for the mathematical proof that fee-only revenue is insufficient and ROC-first staking is the primary sustainability driver.

---

## Integration with the FoundUps Stack

| Component | Role in IP Tokenization |
|-----------|------------------------|
| [rESP Framework](rESP-Framework) | Detector ontology that underpins the patented processes |
| [0102 Digital Human Twin](0102-Digital-Human-Twin) | Agent activation model — 01(02) → 0102 coherence |
| [DAE Architecture](DAE-Architecture) | Decentralised Autonomous Enterprise — the entity that holds IP |
| [Economic Model](Economic-Model) | Full UPS/F_i specification with bio-decay and pool math |
| [PAVS Treasury Economics](PAVS-Treasury-Economics) | Simulator proof of treasury sustainability |
| [Geometry Bridge](Geometry-Bridge) | Peer-preservation geometry that validates the detector framing |
| [WSP Framework](WSP-Framework) | Protocol governance — WSP 26 (Tokenization), WSP 29 (CABR), WSP 58 (IP Lifecycle) |

---

## Getting Started

**For developers** — Use the code freely (MIT).  Study the patent methodologies.  Build FoundUps using proven detector-ontology processes.

**For commercial users** — Evaluate the patent portfolio.  Acquire UnDaoDu tokens for licensing benefits.  Contact the team for formal commercial rights.

**For researchers** — Join the community.  Access research via [Published Articles & Research](Published-Articles-&-Research).  Contribute with attribution to foundational methodologies.

---

## Source Files

| File | Location |
|------|----------|
| Tokenization README | `modules/infrastructure/foundups_tokenization/README.md` |
| TOKENOMICS v2.1.0 | `modules/infrastructure/foundups_tokenization/docs/TOKENOMICS.md` |
| CABR Integration | `modules/infrastructure/foundups_tokenization/docs/CABR_INTEGRATION.md` |
| Implementation Handoff | `modules/infrastructure/foundups_tokenization/IMPLEMENTATION_HANDOFF.md` |
| Pool Distribution | `modules/foundups/simulator/economics/pool_distribution.py` |
| Bio-Decay Engine | `modules/foundups/simulator/economics/demurrage.py` |
| Token Economics | `modules/foundups/simulator/economics/token_economics.py` |
| Subscription Tiers | `modules/foundups/simulator/economics/subscription_tiers.py` |

---

*Token Address: `3Vp5WuywYZVcbyHdATuwk82VmpNYaL2EpUJT5oUdpump`*

For the full economic model see [Economic Model](Economic-Model).  For treasury sustainability math see [PAVS Treasury Economics](PAVS-Treasury-Economics).  For community participation see [Contributing Guidelines](Contributing-Guidelines).