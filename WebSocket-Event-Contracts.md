# WebSocket Event Contracts

Source of truth: `backend/src/socket.js` and frontend socket client usage.

## Connection

- Path: `/socket.io/`
- Transports: websocket, polling
- Auth token sources:
  - `handshake.auth.token`
  - JWT from cookie header (`jwt=...`)

If token is missing/invalid, connection is rejected.

## Client -> Server Events

## `mission:join`
- Payload: `missionId` (string UUID)
- Effect:
  - join `mission:<missionId>` room
  - publish online presence in Valkey (`online:<missionId>`)
  - insert `login` event in `event_log`
  - trigger mission online list broadcast

## `mission:leave`
- Payload: `missionId` (string UUID)
- Effect:
  - leave mission room
  - remove online presence
  - trigger online list broadcast

## `unit:move`
- Payload:
  - `mission_id` (required for broadcast)
  - `id`, `pos_x`, `pos_y`, `pos_z`, `heading`
- Effect:
  - broadcasts `unit:moved` to other sockets in same mission room
  - does not persist (REST update persists final state)

## `cursor:update`
- Payload:
  - `mission_id` + arbitrary cursor metadata
- Effect:
  - broadcasts `cursor:updated` to other sockets in mission room with `user_id` and `username`

## Server -> Client Events

## Presence / mission utility
- `mission:online` -> online user list for a mission

## Real-time domain events (broadcast helpers + route side effects)
- `unit:created`, `unit:updated`, `unit:deleted`, `unit:moved`
- `group:created`, `group:updated`, `group:deleted`
- `contact:created`, `contact:updated`, `contact:deleted`
- `task:created`, `task:updated`, `task:deleted`
- `operation:created`, `operation:updated`, `operation:deleted`
- `operationPhase:created`, `operationPhase:updated`, `operationPhase:deleted`
- `operationRoe:updated`, `operationRoe:deleted`
- `operationNote:created`, `operationNote:updated`, `operationNote:deleted`
- `event:created`
- `message:created`
- membership/request events (`member:*`)

## Typical Payload Shape Notes

- Most `*:created` / `*:updated` events carry full DB row objects.
- Most `*:deleted` events carry at least `{ id }` and sometimes parent IDs.
- Consumers should treat payloads as versioned-by-code and guard optional fields.

## Reliability/Ordering Notes

- No event ACK/retry contract is defined at app level.
- Client should remain resilient by reloading via REST/sync after reconnect.

## Security Notes for Developers

- Room membership checks should be verified/hardened in `mission:join` path.
- Do not trust client-supplied mission identifiers without authorization context.

---

← Previous: [API Endpoint Matrix](API-Endpoint-Matrix) | Next: [Data Model Reference](Data-Model-Reference) →
