# pfMALL — Play Foundups Mall

**The front door to the FoundUps ecosystem.**

pfMALL (Play Foundups Mall) is the web portal at **foundups.com** where stakeholders discover, explore, and enter FoundUps.  It is the first step in the canonical entry flow:

```
foundups.com (pfMALL) → Discord entry → Community → GitHub work
```

pfMALL is not a marketplace in the traditional sense — it is a shell runtime that presents FoundUps as browsable tiles, resolves routes into tenant views, and hands off to each FoundUp's own interface.

---

## What It Does

| Function | Description |
|----------|-------------|
| **Manifest discovery** | Scans `foundup_manifest.json` files across all FoundUp modules |
| **Catalog assembly** | Builds a bounded launch catalog from validated manifests |
| **Route resolution** | Maps shell routes (`/f/gotjunk_001/listings`) to tenant entries |
| **Manifest + overlay merge** | Combines static manifests with optional dynamic overlays |
| **Member presentation** | Stakeholder-facing views for browsing and selecting FoundUps |
| **HTTP API** | Lightweight read-only API for programmatic catalog access |

---

## Architecture

pfMALL is a **non-UI scaffold** — it provides the data layer and routing, with HTML templates for presentation.

```
modules/foundups/pfmall/
├── shell_core.py              # Shell runtime: discovery, catalog, routing
├── api.py                     # Read-only API adapter over shell core
├── http_api.py                # HTTP endpoint for external access
├── member_catalog_export.py   # Catalog export for member presentation
├── member_presentation.py     # Stakeholder-facing view logic
├── static/                    # Web templates
│   ├── index.html             # Main catalog / landing page
│   ├── detail.html            # Individual FoundUp detail view
│   ├── handoff.html           # Handoff page (entry → Discord/GitHub)
│   └── styles.css             # Stylesheet
└── tests/                     # Test suite
```

The shell core is the authority — the API adapter provides a thin read-only surface over it.  All operations are read-only by design.

---

## WSP Compliance

| WSP | Protocol | Relevance |
|-----|----------|-----------|
| WSP 11 | Interface Contract | Typed shell API |
| WSP 72 | Module Independence | No simulator internals leak into pfMALL |
| WSP 84 | Code Reuse | Overlay provider protocol |

---

## Entry Flow

A stakeholder arriving at foundups.com sees the pfMALL catalog — a grid of FoundUp tiles.  Each tile shows the FoundUp's name, status, and domain.  Clicking a tile opens the detail view, which describes what the FoundUp does and how to participate.

From there, the stakeholder can:

1. **Enter via Discord** — the handoff page links to the [Discord Server](Discord-Server-Guide) where community coordination happens
2. **Enter via GitHub** — direct link to the FoundUp's repository for developers who want to contribute code
3. **Choose a subscription tier** — Free / Starter / Basic / Plus / Pro / Enterprise (see [Economic Model](Economic-Model))

---

## API Usage

```python
from modules.foundups.pfmall.api import get_default_shell, list_foundups, get_foundup

shell = get_default_shell()
catalog = list_foundups()          # All available FoundUps
tile = get_foundup("gotjunk_001")  # Single FoundUp detail
```

---

## Relationship to Other Components

| Component | Relationship |
|-----------|-------------|
| [FoundUps Portfolio](FoundUps-Portfolio) | pfMALL presents the same FoundUps listed in the portfolio |
| [Economic Model](Economic-Model) | Subscription tiers are the commercial entry point |
| [Discord Server Guide](Discord-Server-Guide) | pfMALL hands off to Discord for community entry |
| [Simulator](Simulator) | pfMALL reads FoundUp state but never writes to the simulator |

---

## Source Files

| File | Location |
|------|----------|
| pfMALL module | `modules/foundups/pfmall/` |
| Shell core | `modules/foundups/pfmall/shell_core.py` |
| API adapter | `modules/foundups/pfmall/api.py` |
| HTTP endpoint | `modules/foundups/pfmall/http_api.py` |
| Web templates | `modules/foundups/pfmall/static/` |

---

Back to [Wiki Home](Home)