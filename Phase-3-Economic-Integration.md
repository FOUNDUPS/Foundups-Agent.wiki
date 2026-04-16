# Phase 3: Economic Integration

**Status:** ⬜ Planned
**Timeline:** Post Phase 2 completion
**Focus:** Token economy activation, DEX operations, FoundUp Factory, Bitcoin integration, public platform launch
**Prerequisites:** Phase 2 Occam Cake complete — paying user, fail-closed access, stable DEX contracts

Phase 3 activates the economic layer. After Phase 2 proves the execution pipeline works with real users, Phase 3 opens the platform for public FoundUp launches with a working token economy and regenerative fee structures.

---

## Token Economy Activation

### UPS Token Circulation

Phase 2 builds the contracts; Phase 3 activates them with real economic flows:

- **F_0 as sole investor** — the ecosystem itself is the only capital source, no external VCs
- **Subscription accrual** — stakeholders earn 200 UPS/term for allocation to FoundUps
- **Proto-stage bidding** — stakeholders signal confidence by committing UPS to pre-MVP FoundUps
- **CABR-driven rates** — Consensus-Driven Autonomous Benefit Rate computed from actual ecosystem activity
- **F_i exit fees** — HYBRID model (time + activity + size) protecting against extractive dumps

All modeled and validated in the [Simulator](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Simulator) during Phase 2.

### DEX Operations

The DEX mechanics built in Phase 2 Layer 2 go live:

- **Symbol registry** — unique token symbols per FoundUp
- **Order matching** — deterministic order/settlement
- **Role-gated trading** — observer_012, member, agent_trader tiers
- **Fee reinvestment** — trading fees fund new FoundUp launches (no shareholder extraction)
- **Bitcoin backing** — BTC reserves provide stable value foundation

---

## FoundUp Factory

Public platform for launching FoundUps. Grounded in the infrastructure already built:

- **Template system** — repeatable 7-component FoundUp checklist (`FOUNDUP_TEMPLATE.md`)
- **Exfoliation pipeline** — proven by gotjunk spin-out, formalized in `FOUNDUP_EXFOLIATION_PROTOCOL.md`
- **FoundUp lifecycle** — PoC → Proto → MVP stages enforced by the Simulator
- **0102 partnership** — each FoundUp gets a Digital Twin architect
- **Hermes builder** — agent swarms construct the FoundUp, dispatched by OpenClaw
- **Route namespace** — `/f/{foundup_id}` per WSP 104, deployed into pfMALL shell

### Onboarding Flow

Built on the existing `FOUNDUPS_MASTER_ARCHITECTURE.md` five-layer funnel:

```
Discovery → Welcome → Community → Gate → Interior
```

Entitlement tiers (Guest/Visitor/Community/Stakeholder/Operator) gate access at each layer. The concierge system in `public/member/js/account-concierge.js` handles onboarding progression.

---

## Bitcoin Integration

- **Lightning payments** — micro-transactions for FoundUp services
- **BTC reserves** — backing for UPS token stability
- **Cross-FoundUp settlement** — Bitcoin as the interoperability layer
- **DEX pairs** — FoundUp tokens trade against BTC

---

## Multi-FoundUp Ecosystem

Phase 3 scales from the handful of Phase 2 FoundUps to a self-sustaining ecosystem:

- **Exfoliation at scale** — more FoundUps graduating from internal incubation to external repos
- **Dual-remote federation** — externalized FoundUps connected via WSP 103 Federation Protocol
- **pfMALL as storefront** — Mall PWA serves as control shell; FoundUps live in separate repos
- **Cross-FoundUp collaboration** — resource and service exchange via the DEX

---

## Success Criteria

- Working token economy with measurable UPS circulation velocity
- At least 10 active FoundUps (mix of internal and externalized)
- DEX operational with real transactions
- FoundUp Factory launching new instances from templates
- Self-sustaining fee reinvestment cycle (trades fund new launches)
- Bitcoin integration operational (Lightning + BTC reserves)
- Public access — platform open beyond alpha/closed access

---

## Related Pages

- [Phase 2: Platform & Execution](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Phase-2-Agent-Ecosystem) — Prerequisites
- [Phase 4: Planetary Scale](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Phase-4-Planetary-Scale) — Mass adoption
- [Simulator](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Simulator) — Economic modeling
- [CABR Engine](https://github.com/FOUNDUPS/Foundups-Agent/wiki/CABR-Engine) — Benefit rate mechanics
- [PAVS Treasury Economics](https://github.com/FOUNDUPS/Foundups-Agent/wiki/PAVS-Treasury-Economics) — Treasury model
- [Economic Model](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Economic-Model) — UPS token design
- [Tokenized IP System](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Tokenized-IP-System) — IP tokenization