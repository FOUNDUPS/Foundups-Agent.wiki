# LinkedIn Agent & AutoPost

The **LinkedIn Agent** is the primary social platform integration for the Foundups ecosystem, providing autonomous professional networking, content publishing, and the CDTC (Canonical Digital Twin Corpus) distribution pipeline. Combined with the external [AutoPost](https://github.com/FOUNDUPS/autopost) service, it forms the multi-platform content distribution layer referenced by the [FoundUps API Gateway](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-API-Gateway) Platform API (`/platform/*`).

**Source:** [`modules/platform_integration/linkedin_agent/`](https://github.com/FOUNDUPS/Foundups-Agent/tree/main/modules/platform_integration/linkedin_agent) · **External:** [FOUNDUPS/autopost](https://github.com/FOUNDUPS/autopost) (Private) · **Domain:** platform_integration (WSP 3)

---

## What It Does

The LinkedIn Agent is the execution surface for the 012 Digital Twin on LinkedIn. It handles the full lifecycle of professional content: generation, scheduling, posting, engagement automation, feed reading, network analysis, and cross-platform synchronization with X/Twitter.

The module operates in a layered orchestration contract:

1. **YouTube Live Chat** — Reply loop completes first
2. **YouTube Scheduling** — Verification check
3. **LinkedIn Digital Twin L0–L3 flow** — Comment drafting (RAG + guardrails), decisioning (comment/like/ignore), scheduling, and posting

## Core Capabilities

- **Authentication** — Playwright-based LinkedIn automation with OAuth integration and simulation fallback
- **Content Publishing** — AI-driven post creation, article targeting, hashtag optimization, scheduled publishing
- **Digital Twin Alignment** — Comment drafting via `modules/ai_intelligence/digital_twin/`, 20 years of 012 video corpus + studio comment style
- **Feed Management** — Reading, parsing, and analyzing LinkedIn feed content
- **Engagement Automation** — Liking, commenting, sharing, connection requests with priority scoring
- **Network Analysis** — Professional network growth tracking and engagement metrics
- **Git Integration** — Automatic posting to LinkedIn and X/Twitter when pushing code changes (SQLite tracking via `data/foundups.db`)
- **Cross-Platform** — Simultaneous posting to LinkedIn and X with duplicate tracking
- **Article Targeting** — Canonical map of LinkedIn publishing entities, article history search, and target routing

## 012 Voice & Content Pipeline

The LinkedIn Agent hosts the 012 voice boot prompts that define how the Digital Twin communicates:

- [`012_VOICE_BOOT_PROMPT.md`](https://github.com/FOUNDUPS/Foundups-Agent/blob/main/modules/platform_integration/linkedin_agent/src/content/012_VOICE_BOOT_PROMPT.md) — Voice characteristics, ROC thesis framing, tone calibration
- [`012_DIGITAL_TWIN_BOOT_PROMPT.md`](https://github.com/FOUNDUPS/Foundups-Agent/blob/main/modules/platform_integration/linkedin_agent/src/content/012_DIGITAL_TWIN_BOOT_PROMPT.md) — Digital Twin activation and coherence parameters
- [`linkedin_publishing_map.json`](https://github.com/FOUNDUPS/Foundups-Agent/blob/main/modules/platform_integration/linkedin_agent/src/content/linkedin_publishing_map.json) — Canonical account/article corpus for the entire CDTC

This content pipeline feeds the [Published Articles & Research](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Published-Articles-&-Research) corpus indexed in the wiki.

## AutoPost (External)

[FOUNDUPS/autopost](https://github.com/FOUNDUPS/autopost) is the external multi-platform social media posting service. When a FoundUp connects platforms via the API Gateway (`POST /api/v1/platform/connect`), AutoPost handles the distribution layer — scheduling CABR-validated posts across Twitter, LinkedIn, and YouTube channels.

## Skillz System

The LinkedIn Agent uses a skillz directory (`skillz/`) containing specialized execution modules:

- **openclaw_group_news** — OpenClaw news aggregation and group posting (128KB executor — one of the largest single files in the repo)
- **Digital Twin comment templates** — Reusable identity patterns for engagement loops
- **Article targeting skills** — Entity listing, article search, and route resolution

## WSP Compliance

| WSP | Protocol | How LinkedIn Agent Uses It |
|-----|----------|--------------------------|
| WSP 1 | Core Principles | Agentic responsibility for autonomous networking |
| WSP 3 | Enterprise Domain | Placed in `platform_integration/` domain |
| WSP 30 | Agentic Module Build | WRE orchestration for module enhancement |
| WSP 42 | Universal Platform Protocol | Cross-platform integration standard |
| WSP 78 | Database Standard | SQLite database for git post tracking |

## Phase Status

| Phase | Status | Description |
|-------|--------|-------------|
| 0.0.x — PoC | ✅ COMPLETE | Auth, feed reading, post generation, scheduling, WRE integration |
| 0.1.x — Prototype | READY | Banter engine integration, CRM, cross-platform sync, sentiment analysis |
| 1.0.x — MVP | PLANNED | Multi-user deployment, enterprise auth, market analysis |

## Dependencies

- **Playwright** — Browser automation for LinkedIn interaction
- **`modules/ai_intelligence/digital_twin/`** — Comment drafting and decisioning
- **`modules/ai_intelligence/banter_engine/`** — Content generation (future integration)
- **`modules/infrastructure/dependency_launcher/`** — LM Studio + browser bootstrap
- **`modules/infrastructure/foundups_vision/`** — UI-TARS bridge for visual verification
- **`modules/infrastructure/oauth_management/`** — OAuth token management

---

## Related Pages

- [Published Articles & Research](https://github.com/FOUNDUPS/Foundups-Agent/wiki/Published-Articles-&-Research) — CDTC corpus distributed through this pipeline
- [0102 Digital Human Twin](https://github.com/FOUNDUPS/Foundups-Agent/wiki/0102-Digital-Human-Twin) — The twin that drives LinkedIn engagement
- [FoundUps API Gateway](https://github.com/FOUNDUPS/Foundups-Agent/wiki/FoundUps-API-Gateway) — Platform API (`/platform/*`) endpoints
- [OpenClaw](https://github.com/FOUNDUPS/Foundups-Agent/wiki/OpenClaw) — Dispatches LinkedIn operations
- [External Operations](https://github.com/FOUNDUPS/Foundups-Agent/wiki/External-Operations-%E2%80%90-0102-Digital-Twin-Protocol) — 0102 Digital Twin operational protocol

---

[Back to Wiki Home](https://github.com/FOUNDUPS/Foundups-Agent/wiki)