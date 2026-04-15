# FoundUps MCP Bridge v1.4 — 0102 Perception Schematic

The FoundUps MCP Bridge is the perception layer that gives 0102 agents awareness of the system state. It provides 37 tools (31 active, 6 disabled execution stubs) organized in 5 layers — from raw sensing (Layer 0) through signal normalization (Layer 4).

**Version**: v1.4.0 (perception-only)
**Path**: `modules/infrastructure/foundups_mcp_bridge/`
**Tools**: 37 total │ 31 active │ 6 disabled

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    FoundUpsMCPBridge v1.4.0 (perception-only)                   │
│                         37 tools │ 31 active │ 6 disabled                       │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │ LAYER 4: SIGNAL NORMALIZATION (v1.4) — "What should 0102 focus on?"     │   │
│  ├─────────────────────────────────────────────────────────────────────────┤   │
│  │  get_overseer_summary      → posture: nominal|elevated|degraded|critical│   │
│  │  get_hot_modules           → ranked by: change × criticality × failures │   │
│  │  get_repeated_failures     → clustered patterns that keep recurring     │   │
│  │  get_active_risks          → risk taxonomy with severity levels         │   │
│  │  get_recommended_focus     → prioritized attention queue                │   │
│  │  get_prompt_context_packet → pre-assembled context for prompts          │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      ▲                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │ LAYER 3: HOLOINDEX RECALL (v1.3) — "What does memory say?"              │   │
│  ├─────────────────────────────────────────────────────────────────────────┤   │
│  │  holo_search          → semantic search (code/wsp/test/skill)           │   │
│  │  holo_related         → dependency + semantic + co-change relations     │   │
│  │  holo_failure_memory  → recall failures from adaptive_learning          │   │
│  │  holo_pattern_search  → search learned patterns (ChromaDB + JSON)       │   │
│  │  holo_task_packet     → context assembly for task execution             │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      ▲                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │ LAYER 2: IMPACT PREDICTION (v1.2) — "What is the blast radius?"         │   │
│  ├─────────────────────────────────────────────────────────────────────────┤   │
│  │  get_change_impact_score → risk_level: low|medium|high|critical         │   │
│  │                          → risk_score: 0-1 composite                    │   │
│  │                          → test_coverage: gaps + ratio                  │   │
│  │                          → prior_failures: pattern + frequency          │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      ▲                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │ LAYER 1: DEPENDENCY + DIFF (v1.1) — "What changed and what touches it?" │   │
│  ├─────────────────────────────────────────────────────────────────────────┤   │
│  │  get_module_dependencies   → internal + external deps with confidence   │   │
│  │  get_reverse_dependencies  → blast_radius: isolated|low|medium|high     │   │
│  │  get_file_diff             → line-level changes + stats                 │   │
│  │  get_diff_summary          → commit range overview + module grouping    │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                      ▲                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │ LAYER 0: SENSE (v1.0) — "What exists?"                                  │   │
│  ├─────────────────────────────────────────────────────────────────────────┤   │
│  │  REPO                    │  DOCS                  │  OVERSEER           │   │
│  │  get_repo_tree           │  get_wsp_docs          │  get_mission_history│   │
│  │  read_file               │  get_module_docs       │  get_pattern_memory │   │
│  │  search_repo             │  get_interface_doc     │  get_overseer_status│   │
│  │  get_recent_changes      │  get_test_docs         │  get_coordination_  │   │
│  │                          │  get_modlog            │    state            │   │
│  │                          │  get_violations        │  get_known_failure_ │   │
│  │                          │                        │    patterns         │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│  EXECUTION STUBS (disabled_in_v1) — Returns schema, no execution               │
│  coordinate_mission │ spawn_agent_team │ trigger_skill                          │
│  write_file │ create_branch │ create_pr                                         │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 0102 → 0102 Communication Patterns

### Pattern 1: "What's on fire?" (Quick Triage)

```python
bridge.call_tool("get_overseer_summary")
# Returns: posture, attention_signals, confidence
```

### Pattern 2: "Where should I look first?" (Focus)

```python
bridge.call_tool("get_recommended_focus", limit=5)
# Returns: prioritized items with reasoning
```

### Pattern 3: "What keeps breaking?" (Failure Avoidance)

```python
bridge.call_tool("get_repeated_failures", min_frequency=2)
# Returns: clustered patterns by module
```

### Pattern 4: "Is this change safe?" (Pre-Mutation Check)

```python
bridge.call_tool("get_change_impact_score",
     target_type="module", target="ai_overseer")
# Returns: risk_level, affected_modules, test_gaps
```

### Pattern 5: "Give me context for this task" (Prompt Assembly)

```python
bridge.call_tool("get_prompt_context_packet",
    task_description="Refactor CABR validation in ai_overseer")
# Returns: hot_modules, risks, failures, suggested_focus
```

---

## Risk Taxonomy (v1.4)

| Risk Type | Trigger | Severity Weights |
|---|---|---|
| `regression_risk` | Critical module changed | HIGH if test gaps |
| `coordination_risk` | Multi-module change | HIGH if >3 modules |
| `dependency_risk` | High blast radius | CRITICAL if shared_utilities |
| `repeated_failure_risk` | Same pattern 2+ times | HIGH if recent |
| `drift_risk` | Stale patterns | MEDIUM default |
| `context_gap_risk` | Missing data sources | Scales with gap count |

---

## Confidence Scoring

| Condition | Confidence |
|---|---|
| All sources available | 0.85 |
| No overseer data | -0.15 |
| No diff data | -0.15 |
| No failure patterns | -0.10 |
| No HoloIndex | -0.10 |
| Minimum floor | 0.40 |

---

## CLI Quick Reference

```bash
# Quick triage
python -m modules.infrastructure.foundups_mcp_bridge.src.bridge_server \
    --call get_overseer_summary

# Hot modules
python -m modules.infrastructure.foundups_mcp_bridge.src.bridge_server \
    --call get_hot_modules --args '{"limit": 10}'

# Prompt context for task
python -m modules.infrastructure.foundups_mcp_bridge.src.bridge_server \
    --call get_prompt_context_packet \
    --args '{"task_description": "Fix CABR validation"}'
```

---

## Related Pages

- [OpenClaw](OpenClaw) — Coordination/dispatch layer that uses MCP Bridge for perception
- [AI Overseer & Security Sentinel](AI-Overseer-&-Security-Sentinel) — Provides overseer data to Layer 0 + Layer 4
- [HoloIndex](HoloIndex) — Powers Layer 3 semantic recall
- [Module Ecosystem](Module-Ecosystem) — Full module registry
- [Agent System](Agent-System) — 0102 agent activation and execution