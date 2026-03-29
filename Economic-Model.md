# Economic Model

The Foundups economic model is built on a single thesis: **ROC (Return on Compute) replaces ROI (Return on Investment)** as the fundamental economic primitive. Where capitalism measures value through capital returns, Foundups measures value through compute returns. Compute is the new labor. Every human with access to compute can launch a FoundUp — a compute-native venture that produces value without requiring capital.

---

## The ROC Thesis

**Capitalism = ROI**. The entire system — venture capital, startups, public markets — is organized around deploying capital to generate returns on capital. This worked when capital was the scarce resource. But compute is now the scarce resource, and AI makes compute the primary means of production.

**Post-ROI = ROC**. Return on Compute measures the value generated per unit of compute deployed. When you assign compute to a FoundUp, you're making an investment — not of money, but of compute. The return comes in UPS tokens proportional to the value your compute helped create.

The transition from ROI to ROC isn't theoretical. It's already happening: companies now give employees compute alongside salary. Foundups formalizes this shift into a complete economic framework.

---

## UPS Token

**UPS** is the native token of the Foundups ecosystem.

| Property | Value |
|----------|-------|
| Peg | 1 UPS = 1 satoshi (100 millionth of 1 BTC) |
| Settlement | BTC reserves (Hotel California property: BTC enters reserves, never exits) |
| Velocity | Enforced via demurrage — UPS must circulate, not be hoarded |
| Reinvestment | 80% of net profits launch more FoundUps (compound compute) |

### F_i Tokens

Each individual FoundUp also generates **F_i tokens** — instance-specific tokens that represent stake in that particular FoundUp. F_i tokens track contribution and value distribution at the FoundUp level, while UPS operates at the ecosystem level.

---

## Subscription Tiers

Participation is through compute subscription tiers (from the [litepaper](https://foundups.com/litepaper.html)):

| Tier | Access | Compute Allocation |
|------|--------|-------------------|
| **Free** | Basic ecosystem access | Minimal compute |
| **Spark** | Early adopter access | Entry-level compute allocation |
| **Explorer** | Full ecosystem participation | Standard compute allocation |
| **Builder** | Active FoundUp development | Enhanced compute + priority assignment |
| **Founder** | Full governance participation | Maximum compute + founding stake |

Your subscription purchases compute that gets directed toward FoundUps you choose. As those FoundUps generate value, you receive UPS proportional to your compute contribution.

---

## V3 Engine

The **V3 Engine** (Verification → Validation → Valuation) is the value assessment framework:

1. **Verification**: Is the FoundUp's claimed output real? Automated checks confirm that code was written, services were delivered, or products were created.
2. **Validation**: Does the output meet quality standards? WSP compliance, test coverage, and peer review validate the work.
3. **Valuation**: What is the output worth? Market signals, utility metrics, and ecosystem demand determine token distribution.

The V3 Engine prevents gaming — you can't claim value without producing it, and the verification is automated.

---

## CABR Economics

The **CABR (Continuous Autonomous Build & Repair)** loop is both a technical and economic mechanism:

**Calibrate**: Assess current FoundUp state, market conditions, and compute availability.
**Act**: Execute the highest-priority tasks using allocated compute.
**Build**: Produce value — code, content, services, products.
**Repair**: Fix issues, optimize performance, reduce technical debt.

Each CABR cycle consumes compute and (ideally) produces value. The ratio of value produced to compute consumed is the ROC for that cycle. FoundUps that consistently produce positive ROC receive more compute allocation. FoundUps that don't are deprioritized.

---

## Proof of Benefit

Unlike Proof of Work (energy burn) or Proof of Stake (capital lock), Foundups uses **Proof of Benefit** — compute allocation is justified by demonstrable benefit to the ecosystem and its participants. The V3 Engine measures benefit; the token distribution rewards it.

---

## Simulator

The economic model is validated through the **Foundups sustainability simulator** at `modules/foundups/simulator/`. The simulator models:

- Multi-agent token economics with UPS and F_i tokens
- Demurrage mechanics and velocity enforcement
- BTC reserve operations (Hotel California constraint)
- DEX (Decentralized Exchange) prototype for UPS/F_i trading
- Market dynamics with multiple participant types
- Sustainability thresholds and failure conditions

The simulator ensures the economic model works before real tokens are deployed. It's the empirical validation layer for the ROC thesis.

**Source**: [`modules/foundups/simulator/`](https://github.com/FOUNDUPS/Foundups-Agent/tree/main/modules/foundups/simulator)

---

## Decentralized Autonomous Ecosystems (DAEs)

FoundUps operate as **DAEs** — not traditional DAOs (Decentralized Autonomous Organizations) with governance tokens and voting. DAEs are compute-native ecosystems where:

- There are no employees, partners, or customers — only **012 stakeholders** directing compute
- Governance is proportional to compute contribution, not capital ownership
- 80% reinvestment creates compound compute effects
- Each FoundUp is an independent economic node that can be exfoliated (spun out) when mature

The progression: DAOs → DANOs (Decentralized Autonomous Nonprofits) → smartDAOs → DAEs.

---

## WSP Economic Protocols

| WSP | Protocol | Purpose |
|-----|----------|---------|
| WSP 100 | DAE SmartDAO Escalation | Governance escalation rules for DAEs |
| WSP 101 | UPS Utility Classification | Token utility categories and classification |

---

## Related Pages

- [Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki) — Project overview and ROC thesis
- [FoundUps Portfolio](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-Portfolio) — Active FoundUp instances and participation model
- [OpenClaw](https://github.com/FOUNDUPS/Foundups-Agent/wiki/OpenClaw) — Swarm execution layer
- [Published Articles & Research](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Published-Articles-&-Research) — ROC thesis evolution across the CDTC corpus
- [Phase 3 Economic Integration](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Phase-3-Economic-Integration) — Token launch roadmap
- [Litepaper](https://foundups.com/litepaper.html) — Full economic model specification

---

[Back to Wiki Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki)