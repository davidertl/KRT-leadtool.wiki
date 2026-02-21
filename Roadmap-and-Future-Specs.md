# Roadmap and Future Specs

This page captures planned/aspirational capabilities from:
- `localdoc/features.md`
- `localdoc/star_citizen_navigation_server_spec.md`

These items are design goals, not guaranteed current behavior.

## Command & Control Expansion Ideas
- Enhanced COP layering (hotzones, restrictions, route overlays)
- Additional task workflow states (draft/approved/active/completed/aborted)
- Deconfliction helpers for route/position conflicts
- Expanded logistics flows (supply, medevac, shuttle operations)

## Intel and Reporting Expansion
- Richer intel objects with source-confidence lifecycle
- Stale-intel handling and better trend analysis
- Heatmap/pattern analysis for recurring contact activity

## AAR / Training Enhancements
- Timeline playback and KPI summaries
- Lessons-learned tagging and retrospective templates

## Navigation Engine Long-Term Direction
- Patch-aware extraction pipeline
- Normalization layer with validated coordinate model
- Multi-system support with galaxy offsets
- Generated orbital marker set (OM1..OM6) per body
- Versioned navigation graph updates per patch

## Integration Boundaries
- Keep integrations passive and policy-compliant.
- Avoid any anti-cheat-risk behavior.
- Prefer structured imports (coordinates, logs, reports) where legal and stable.

## Current Implementation vs Future Scope
- Current implementation already includes core map/navigation/tasking/comms/event logging.
- Roadmap items above should be treated as next-phase planning and prioritized after security hardening and test coverage improvements.

---

← Previous: [Security Hardening Status](Security-Hardening-Status) | Next: [Glossary and Limitations](Glossary-and-Limitations) →