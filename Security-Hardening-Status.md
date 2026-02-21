# Security Hardening Status

This page summarizes the current hardening focus based on `localdoc/security_audit.md` and `localdoc/codex_audit.md`.

## Current Priority Areas

## 1) Authorization Consistency
- Mission-scoped resources must enforce mission membership server-side.
- Single-resource routes (`/:id`) require mission ownership/membership checks before read/write/delete.
- WebSocket mission room join must validate membership before `mission:join` succeeds.

## 2) Role-Based Enforcement
- UI role gating exists, but backend role checks must be consistently enforced.
- Mutating actions should be restricted by mission role (`gesamtlead`, `gruppenlead`, `teamlead`) where applicable.

## 3) Secret Management
- No permissive production fallbacks for security-critical secrets.
- `JWT_SECRET` and `SESSION_SECRET` must be explicit in production environments.

## 4) Abuse Resistance
- Add rate limiting for sensitive REST endpoints and websocket high-frequency events.
- Restrict high-impact operations (e.g., navigation reset/reseed, bulk sync actions) to privileged roles.

## Additional Risk Notes
- Some endpoints still rely on broad `requireAuth` instead of mission/role-specific authorization.
- Input validation exists in many routes but should be paired with strict whitelist updates for dynamic SQL field updates.
- CSRF posture is partially mitigated by current cookie/cors setup; defense-in-depth improvements are recommended.

## Status Snapshot
- Static code audits completed.
- Runtime role-matrix verification still required.
- Hardening implementation is in progress.

## Recommended Operational Practice (Current)
- Treat this system as controlled-access while hardening is underway.
- Restrict account issuance to trusted members.
- Monitor backend logs and event anomalies during live ops.

---

← Previous: [Deployment Profiles and Environment](Deployment-Profiles-and-Environment) | Next: [Roadmap and Future Specs](Roadmap-and-Future-Specs) →