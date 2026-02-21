# API Endpoint Matrix

This matrix documents mounted backend endpoints and their primary middleware/auth expectations.

Source of truth:
- `backend/src/app.js` (mounted route groups)
- `backend/src/routes/*.js` (endpoint definitions)

Note: `backend/src/routes/teams.js` exists but is **not mounted**.

## Auth

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| GET | `/api/auth/discord` | Passport | Start Discord OAuth |
| GET | `/api/auth/discord/callback` | Passport | OAuth callback, set JWT cookie |
| GET | `/api/auth/me` | `requireAuth` | Current authenticated user |
| POST | `/api/auth/logout` | none | Clear JWT cookie / logout |
| GET | `/api/auth/failed` | none | Auth failure response |

## Missions

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| GET | `/api/missions` | `requireAuth` | List missions where user is member |
| GET | `/api/missions/public` | `requireAuth` | List public missions |
| GET | `/api/missions/:id` | `requireAuth` | Get one mission (member-scoped via SQL) |
| POST | `/api/missions` | `requireAuth`, `validate(createMission)` | Create mission |
| PUT | `/api/missions/:id` | `requireAuth`, `validate(updateMission)` | Update mission (owner-scoped in SQL) |
| DELETE | `/api/missions/:id` | `requireAuth` | Delete mission (owner-scoped in SQL) |
| POST | `/api/missions/:id/members` | `requireAuth` | Add member (legacy path) |

## Members / Join Requests

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| POST | `/api/members/join` | `requireAuth` | Request join by code |
| POST | `/api/members/join-public` | `requireAuth` | Directly join public mission |
| GET | `/api/members/:mission_id/requests` | `requireAuth`, `requireMissionMember` | List pending requests |
| POST | `/api/members/:mission_id/requests/:requestId/accept` | `requireAuth`, `requireMissionMember` | Accept request + assign role |
| POST | `/api/members/:mission_id/requests/:requestId/decline` | `requireAuth`, `requireMissionMember` | Decline request |
| GET | `/api/members/:mission_id/members` | `requireAuth`, `requireMissionMember` | List mission members |
| PUT | `/api/members/:mission_id/members/:userId` | `requireAuth`, `requireMissionMember` | Update mission member role/groups |
| DELETE | `/api/members/:mission_id/members/:userId` | `requireAuth`, `requireMissionMember` | Remove member |
| POST | `/api/members/:mission_id/leave` | `requireAuth`, `requireMissionMember` | Leave mission |

## Units / Groups / Waypoints / History

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| GET | `/api/units` | `requireAuth`, `requireMissionMember` | List units by mission |
| GET | `/api/units/:id` | `requireAuth` | Get single unit |
| POST | `/api/units` | `requireAuth`, `validate(createUnit)`, `requireMissionMember` | Create unit |
| PUT | `/api/units/:id` | `requireAuth`, `validate(updateUnit)` | Update unit |
| DELETE | `/api/units/:id` | `requireAuth` | Delete unit |
| PATCH | `/api/units/batch-position` | `requireAuth`, `validate(batchPosition)` | Batch move units |
| GET | `/api/groups` | `requireAuth`, `requireMissionMember` | List groups by mission |
| POST | `/api/groups` | `requireAuth`, `validate(createGroup)`, `requireMissionMember` | Create group |
| PUT | `/api/groups/:id` | `requireAuth`, `validate(updateGroup)` | Update group |
| DELETE | `/api/groups/:id` | `requireAuth` | Delete group |
| GET | `/api/waypoints` | `requireAuth` | List waypoints by unit |
| POST | `/api/waypoints` | `requireAuth`, `validate(createWaypoint)` | Create waypoint |
| DELETE | `/api/waypoints/:id` | `requireAuth` | Delete waypoint |
| DELETE | `/api/waypoints/unit/:unit_id` | `requireAuth` | Clear unit waypoints |
| GET | `/api/history/:unit_id` | `requireAuth` | Unit history |
| POST | `/api/history/:unit_id/undo` | `requireAuth` | Undo last history entry |

## Contacts / Tasks / Messages / Events

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| GET | `/api/contacts` | `requireAuth`, `requireMissionMember` | List contacts |
| POST | `/api/contacts` | `requireAuth`, `validate(createContact)`, `requireMissionMember` | Create SPOTREP/contact |
| PUT | `/api/contacts/:id` | `requireAuth`, `validate(updateContact)` | Update contact |
| DELETE | `/api/contacts/:id` | `requireAuth` | Delete contact |
| GET | `/api/tasks` | `requireAuth`, `requireMissionMember` | List tasks |
| POST | `/api/tasks` | `requireAuth`, `validate(createTask)`, `requireMissionMember` | Create task |
| PUT | `/api/tasks/:id` | `requireAuth`, `validate(updateTask)` | Update task |
| DELETE | `/api/tasks/:id` | `requireAuth` | Delete task |
| GET | `/api/messages` | `requireAuth`, `requireMissionMember` | List quick messages |
| POST | `/api/messages` | `requireAuth`, `validate(createMessage)`, `requireMissionMember` | Send quick message |
| GET | `/api/events` | `requireAuth`, `requireMissionMember` | List event log |
| GET | `/api/events/export` | `requireAuth`, `requireMissionMember` | Export event CSV |
| POST | `/api/events` | `requireAuth`, `validate(createEvent)`, `requireMissionMember` | Create event |

## Operations Domain

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| GET | `/api/operations` | `requireAuth`, `requireMissionMember` | List operations |
| GET | `/api/operations/:id` | `requireAuth` | Get operation |
| POST | `/api/operations` | `requireAuth`, `validate(createOp)`, `requireMissionMember` | Create operation |
| PUT | `/api/operations/:id` | `requireAuth`, `validate(updateOp)` | Update operation |
| DELETE | `/api/operations/:id` | `requireAuth` | Delete operation |
| GET | `/api/operation-phases` | `requireAuth` | List phases |
| POST | `/api/operation-phases` | `requireAuth`, `validate(createPhase)` | Create phase |
| PUT | `/api/operation-phases/:id` | `requireAuth`, `validate(updatePhase)` | Update phase |
| DELETE | `/api/operation-phases/:id` | `requireAuth` | Delete phase |
| GET | `/api/operation-roe` | `requireAuth` | List operation ROE overrides |
| POST | `/api/operation-roe` | `requireAuth`, `validate(upsertRoe)` | Upsert ROE override |
| DELETE | `/api/operation-roe/:id` | `requireAuth` | Delete ROE override |
| GET | `/api/operation-notes` | `requireAuth` | List operation notes |
| POST | `/api/operation-notes` | `requireAuth`, `validate(createNote)` | Create note |
| PUT | `/api/operation-notes/:id` | `requireAuth`, `validate(updateNote)` | Update own note |
| DELETE | `/api/operation-notes/:id` | `requireAuth` | Delete own note |

## Navigation / Bookmarks / Sync / Ship Images / Health

| Method | Path | Middleware | Purpose |
|---|---|---|---|
| GET | `/api/navigation/systems` | `requireAuth` | List systems |
| GET | `/api/navigation/systems/:id` | `requireAuth` | Get system graph payload |
| GET | `/api/navigation/bodies` | `requireAuth` | List bodies |
| GET | `/api/navigation/points` | `requireAuth` | List nav points |
| GET | `/api/navigation/edges` | `requireAuth` | List jump edges |
| GET | `/api/navigation/route` | `requireAuth` | Route planner |
| DELETE | `/api/navigation/reset` | `requireAuth` | Reset nav data |
| POST | `/api/navigation/reseed` | `requireAuth` | Reseed nav data |
| GET | `/api/bookmarks` | `requireAuth`, `requireMissionMember` | List bookmarks |
| POST | `/api/bookmarks` | `requireAuth`, `validate(createBookmark)`, `requireMissionMember` | Create bookmark |
| PUT | `/api/bookmarks/:id` | `requireAuth`, `validate(...)` | Update own bookmark |
| DELETE | `/api/bookmarks/:id` | `requireAuth` | Delete own bookmark |
| GET | `/api/sync` | `requireAuth`, `requireMissionMember` | Delta sync |
| GET | `/api/ship-images/names` | `requireAuth` | Ship name list |
| GET | `/api/ship-images` | `requireAuth` | Ship images list |
| GET | `/api/ship-images/lookup/:shipType` | `requireAuth` | Ship lookup/cache fill |
| POST | `/api/ship-images` | `requireAuth` | Upsert ship image |
| DELETE | `/api/ship-images/:id` | `requireAuth` | Delete image row |
| POST | `/api/ship-images/sync-all` | `requireAuth` | Bulk sync images |
| GET | `/api/health` | none | Health check |

---

← Previous: [Developer Flows and API](Developer-Flows-and-API) | Next: [WebSocket Event Contracts](WebSocket-Event-Contracts) →
