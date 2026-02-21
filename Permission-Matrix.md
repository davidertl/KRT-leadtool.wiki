# Permission Matrix

This page maps intended mission-role behavior to current implementation patterns.

## Role Definitions

- `gesamtlead`: full mission authority
- `gruppenlead`: scoped group authority
- `teamlead`: operational participation, limited control

## Intended vs Current (High-Level)

| Area | Intended | Current Implementation Snapshot |
|---|---|---|
| Mission administration | gesamtlead | Mostly enforced in member-management flows |
| Request approval | gesamtlead/gruppenlead | Enforced in `/api/members/.../accept|decline` |
| Group-scoped control | gruppenlead scope | Partially represented; not uniformly enforced across all routes |
| General mission mutation | not teamlead by default | Some routes rely on UI gating, backend hardening ongoing |

## Middleware and Enforcement Primitives

- `requireAuth`: authenticated user required
- `requireMissionMember`: mission membership required (via mission_id)
- `requireRole(...roles)`: global user role (currently underused)
- `requireGesamtlead`, `requireGruppenlead`, `canEditGroup`: available helpers, not yet consistently applied

## Route Family Matrix (Developer-Oriented)

| Route Family | Read | Write | Notes |
|---|---|---|---|
| Missions | Member/owner scoped | owner scoped in SQL for update/delete | create sets creator as gesamtlead |
| Members | mission member | gesamtlead/gruppenlead checks inline | strongest current role checks |
| Units/Groups/Contacts/Tasks | mixed mission/member checks | write checks inconsistent by route | hardening priority |
| Operations domain | mixed | mixed | many write paths auth-only |
| Navigation reset/reseed | auth-only | auth-only | high-impact actions; should be stricter |
| Ship-image sync | auth-only | auth-only | should likely be privileged/cooldown-limited |

## Recommended Target Matrix (Practical)

| Action Class | teamlead | gruppenlead | gesamtlead |
|---|---:|---:|---:|
| View mission state | ✅ | ✅ | ✅ |
| Send comms/status | ✅ | ✅ | ✅ |
| Create/update own operational records | ⚠️ scope-limited | ✅ scope-limited | ✅ |
| Approve/decline join requests | ❌ | ✅ (teamlead assignment) | ✅ |
| Change mission-level visibility/settings | ❌ | ❌ | ✅ |
| Reset/reseed global navigation data | ❌ | ❌ | ✅ (or platform admin only) |

Legend:
- ✅ allowed
- ❌ not allowed
- ⚠️ allowed with strict scope (e.g., own unit/group assignment)

## Developer Action Items

1. Normalize route protection for all mission-scoped `/:id` endpoints.
2. Apply role-aware middleware consistently to mutating endpoints.
3. Keep UI role gating aligned with backend authorization rules.
4. Add route-level permission tests for each role.

---

← Previous: [Data Model Reference](Data-Model-Reference) | Next: [Deployment Profiles and Environment](Deployment-Profiles-and-Environment) →
