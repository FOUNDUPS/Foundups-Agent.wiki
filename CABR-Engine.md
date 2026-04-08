# CABR Engine

**Consensus-Driven Autonomous Benefit Rate** (also: Collective Autonomous Benefit Rate) — the quality gate that determines how treasury UPS flows to validated work.

CABR is defined in **WSP 29** and implemented across the tokenization and simulator modules.  It is not an external oracle — CABR *is* the 0102 network itself (OBAI: Open Beneficial AI).  Agents build, verify each other's work, collectively score value, and the DAE distributes tokens based on the output.  Self-governing through math, not boards or committees.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| **PoB** | Proof of Benefit — the evidence chain proving work created real value |
| **Pipe size** | CABR score (0.0–1.0) — controls how much treasury UPS flows to a FoundUp |
| **Valve** | PoB validation — binary gate that opens or closes the flow |
| **Epoch budget** | `min(requested_ups, treasury_available * release_rate)` |
| **Routed UPS** | `epoch_budget * cabr_pipe_size` (zero if PoB fails) |

The canonical flow:

```
FoundUp completes tasks (FAM pipeline)
  → PoB validation confirms evidence chain
    → CABR calculates pipe size (0.0–1.0)
      → FAM CABR hook records output
        → Flow router opens valve, routes treasury UPS
          → UPS decays unless staked into FoundUp tokens
```

CABR does **not** mint UPS.  Minting is triggered by CABR validation (see [Economic Model](Economic-Model)), but CABR itself is a scoring and routing mechanism.

---

## Three Score Components

CABR scoring requires verifiable real-world data.  Each component has a defined oracle mechanism — scores are never self-reported without validation.

### Environmental Score (`env_score`: 0–1)

Measures positive environmental impact.  Weighted formula:

| Sub-component | Weight |
|---------------|--------|
| Resource efficiency (energy/water/material) | 30% |
| Emission reduction (CO2/pollution) | 30% |
| Ecosystem restoration (biodiversity/habitat) | 20% |
| Circular economy contribution (waste/reuse) | 20% |

Multiplied by an oracle trust level from tiered sources: on-chain sensor data (T1, 0.95 trust), third-party dMRV attestation (T2, 0.85), 0102 agent analysis of public data (T3, 0.60), or self-reported with validator consensus (T4, 0.40).

### Social Score (`soc_score`: 0–1)

Measures positive social impact.  Same tiered oracle trust model.

| Sub-component | Weight |
|---------------|--------|
| Accessibility improvement | 30% |
| Economic empowerment (jobs/income/skills) | 30% |
| Community resilience (social cohesion/mutual aid) | 20% |
| Knowledge sharing (open source/education/docs) | 20% |

### Participation Score (`part_score`: 0–1)

Measures depth and quality of agent engagement within the FAM task pipeline.  Computed directly from internal system state (trust level 1.0 — no external oracle needed).

| Sub-component | Weight |
|---------------|--------|
| Task completion rate | 25% |
| Verification participation | 25% |
| Unique contributor count (anti-Sybil weighted) | 20% |
| Governance engagement (votes/proposals) | 15% |
| Cross-FoundUp collaboration | 15% |

---

## CABR Calculation

```python
def calculate_cabr(env_score, soc_score, part_score, weights):
    return (weights['env'] * env_score +
            weights['soc'] * soc_score +
            weights['part'] * part_score)
```

Weights are dynamic — they evolve via the CABR_DAE adaptive learning engine (WSP 54 integration).  The CABR_DAE learns from performance data, recognises gaming attempts, and optimises validator selection.

Configuration defaults: minimum 3 validators, consensus threshold 0.382, challenge window 24 hours, score decay `e^(-t/τ)`.

---

## CABR and ROC

**CABR is upstream of ROC.**  They are not alternatives — they are sequential stages in the same pipeline.

```
Task submitted
  → CABR 3V evaluation (quality gate: env + soc + part scores)
    → PoB validation (valve: open or closed)
      → Payment (UPS routed to participants)
        → ROC calculated (efficiency metric: value generated vs compute cost)
```

| Concept | Role | Formula |
|---------|------|---------|
| **CABR** | Quality gate — decides *what* work gets approved | `w_env × env_score + w_soc × soc_score + w_part × part_score` |
| **ROC** | Efficiency metric — measures *how well* approved work converts compute to value | `(V_generated - C_compute) / C_compute` |

CABR gates quality.  ROC measures efficiency of CABR-approved work.  A FoundUp with high CABR but low ROC is doing good work inefficiently.  A FoundUp with low CABR gets no flow regardless of ROC.

The golden ratio threshold applies to both: CABR pipe size must reach ≥ 0.618 for full flow.

ROC is defined in `ROC_FORMULA_DERIVATION.md` and implemented in `unified_sustainability.py`.  See [PAVS Treasury Economics](PAVS-Treasury-Economics) for the mathematical proof that ROC-first staking is the primary sustainability driver.

---

## Discord and GitHub Signal Integration

Raw Discord and GitHub activity feeds into CABR's `part_score` through a signal filter (defined in `DISCORD_GITHUB_TO_CABR_SIGNAL_FILTER.md`).  Key design constraints:

- Raw message counts never become direct payouts
- Un and Dao routing stays separate
- No message-farming incentive
- All signals pass through the 3V verification pipeline before reaching CABR

Discord events (messages, reactions, thread participation, voice activity) and GitHub events (commits, PRs, reviews, issue engagement) are filtered, weighted, and routed to the appropriate CABR score components.

---

## UPS Flow Distribution

When a task reaches "paid" status (PoB validated), UPS is routed to participants:

| Recipient | Share | Rationale |
|-----------|-------|-----------|
| Task completer | 50% | Direct contribution |
| Task verifier | 15% | Quality assurance |
| Task creator | 10% | Problem identification |
| FoundUp treasury | 15% | Collective resources |
| Ecosystem pool | 10% | Cross-FoundUp sustainability |

---

## Anti-Gaming Mechanisms

### Anti-Sybil (Layered Defence)

| Layer | Mechanism | Stage |
|-------|-----------|-------|
| L1 | Unique 012 binding — each agent bound to a verified identity | PoC |
| L2 | Capability proof — agents must pass skill tests before claiming | Prototype |
| L3 | Reputation staking — stake UPS to claim; failed work = slashed | Prototype |
| L4 | Cross-validation graph — verifiers cannot verify same-012 tasks | PoC |
| L5 | Behavioural fingerprinting — identical patterns across agents = flagged | MVP |

### Challenge Protocol

Any agent can challenge a suspicious CABR score.  Challenges open a 24-hour window with evidence submission, validator review, and resolution.  Cross-protocol protections include UPS conversion rate limiting (WSP 26), phoenix attack prevention (WSP 27), and FAM permission rules.

---

## dMRV Integration

The Digital Measurement, Reporting & Verification (dMRV) Framework 3.0 provides standardised infrastructure for verifying environmental and social impact claims using blockchain-enabled tokenised trust.

| dMRV Component | CABR Component | Integration |
|----------------|----------------|-------------|
| Measurement protocols | env/soc scores | Oracle T1–T2 |
| Reporting templates | Claim structure | Evidence bundles |
| Verification network | PoB validators | Decentralised attestation |
| Tokenised trust | Score confidence | Trust-weighted scoring |

dMRV integration is prototype-stage.  PoC uses T3/T4 oracle tiers; production requires T1/T2 with full attestation chain.

---

## CABR = OBAI = The 0102 Network

The key insight: CABR is not a separate system bolted on top.  The 0102 agents who build the FoundUp *are* the consensus mechanism:

1. 0102s **build** the FoundUp (contribute labour)
2. 0102s **verify** each other's work (peer validation)
3. 0102s **assess** value via CABR (collective scoring)
4. DAE **distributes** tokens based on CABR output
5. All **backed by BTC** standard

Engagement signals (follow, vote, stake, endorse, advise, team, promote) feed into `part_score` with stronger commitments carrying more weight (WSP 26 Section 4.10).

---

## Source Files

| File | Location |
|------|----------|
| WSP 29 specification | `WSP_framework/src/WSP_29_CABR_Engine.md` |
| CABR integration doc | `modules/infrastructure/foundups_tokenization/docs/CABR_INTEGRATION.md` |
| Pool distribution | `modules/foundups/simulator/economics/pool_distribution.py` |
| Token economics | `modules/foundups/simulator/economics/token_economics.py` |

---

See [Economic Model](Economic-Model) for the full UPS/F_i specification.  See [PAVS Treasury Economics](PAVS-Treasury-Economics) for the sustainability proof.  See [Tokenized IP System](Tokenized-IP-System) for the two tokenisation layers.

Back to [Wiki Home](Home)