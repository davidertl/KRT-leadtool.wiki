# Developer Flows and API

This page documents developer-relevant request/response flows and runtime behavior.

## Developer Reference Pages

- [API Endpoint Matrix](API-Endpoint-Matrix)
- [WebSocket Event Contracts](WebSocket-Event-Contracts)
- [Data Model Reference](Data-Model-Reference)
- [Permission Matrix](Permission-Matrix)
- [Deployment Profiles and Environment](Deployment-Profiles-and-Environment)

## 1) End-to-End Request Flow

1. Frontend calls REST endpoints with `credentials: include`.
2. Backend authenticates via JWT cookie/header (`requireAuth`).
3. Route handlers perform validation and DB operations.
4. Mutations broadcast mission events via Socket.IO.
5. Frontend store updates from REST responses and socket events.

## 2) Mission Load Flow (MapPage)

On map enter, frontend performs parallel data bootstrap:
- `/api/units?mission_id=...`
- `/api/groups?mission_id=...`
- `/api/contacts?mission_id=...&active_only=true`
- `/api/tasks?mission_id=...`
- `/api/operations?mission_id=...`
- `/api/events?mission_id=...&limit=100`
- `/api/messages?mission_id=...&limit=100`
- `/api/bookmarks?mission_id=...`
- `/api/navigation/systems`
- `/api/waypoints?mission_id=...` (see limitation note)
- `/api/members/:mission_id/members`
- `/api/members/:mission_id/requests`
- `/api/missions/:mission_id`

Then it opens socket connection and joins mission room.

## 3) Real-Time Event Flow

Backend emits/broadcasts domain events including:
- `unit:created|updated|deleted|moved`
- `group:created|updated|deleted`
- `contact:created|updated|deleted`
- `task:created|updated|deleted`
- `operation:*`, `operationPhase:*`, `operationRoe:*`, `operationNote:*`
- `event:created`, `message:created`
- member/join-request related events
- `mission:online` presence list updates

Frontend socket listeners map these to Zustand store mutators.

## 4) Core API Domain Groups

- Auth: `/api/auth/*`
- Missions and members: `/api/missions/*`, `/api/members/*`
- Units/groups/waypoints/history: `/api/units/*`, `/api/groups/*`, `/api/waypoints/*`, `/api/history/*`
- Contacts/tasks/messages/events: `/api/contacts/*`, `/api/tasks/*`, `/api/messages/*`, `/api/events/*`
- Operations domain: `/api/operations/*`, `/api/operation-phases/*`, `/api/operation-roe/*`, `/api/operation-notes/*`
- Map/navigation/bookmarks/sync: `/api/navigation/*`, `/api/bookmarks/*`, `/api/sync/*`
- Assets/health: `/api/ship-images/*`, `/api/health`

## 5) Validation and Middleware

- Zod schemas in backend validation layer cover many create/update routes.
- `requireAuth` is globally used for protected routes.
- `requireMissionMember` is used on many list/create mission-scoped handlers.
- Some route-level authorization consistency is still under hardening.

## 6) Data and State Model Notes

- Persons are stored in `units` with `unit_type='person'`.
- Person-to-ship relation uses `parent_unit_id`.
- Many UI modules derive visibility/permissions from `myMissionRole`.
- Offline cache uses IndexedDB and is reconciled with `/api/sync` after reconnect.

## 7) Known Dev Caveats

- Route protection consistency differs between collection routes and some single-resource routes.
- Waypoint list endpoint is unit-centric while map preload requests mission-level data.
- Keep REST response handling defensive in frontend (`safeFetch` patterns already used in map bootstrap).

## 8) Recommended Next Dev Docs (Optional)

To further improve developer onboarding, consider adding:
- sequence diagrams for login/bootstrap/sync
- event contract table (payload schema per socket event)
- role/permission matrix per endpoint

---

← Previous: [API, Admin, and Troubleshooting](API-Admin-and-Troubleshooting) | Next: [API Endpoint Matrix](API-Endpoint-Matrix) →
