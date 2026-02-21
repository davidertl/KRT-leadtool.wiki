# API, Admin, and Troubleshooting

## API Route Groups

Mounted route groups:
- `/api/health`
- `/api/auth`
- `/api/missions`
- `/api/members`
- `/api/units`
- `/api/groups`
- `/api/contacts`
- `/api/tasks`
- `/api/messages`
- `/api/events`
- `/api/operations`
- `/api/operation-phases`
- `/api/operation-roe`
- `/api/operation-notes`
- `/api/navigation`
- `/api/bookmarks`
- `/api/waypoints`
- `/api/history`
- `/api/sync`
- `/api/ship-images`

## Admin & Maintenance

- Use `/api/health` for service status
- Keep `.env` secrets strong and unique
- Keep Discord callback URL, APP_URL, and domain config aligned
- Use compose logs for diagnosis:
  - `docker compose logs -f backend`
  - `docker compose logs -f nginx`
- Validate setup/backup scripts before production usage

## Troubleshooting

### Login fails
- Verify Discord callback URL and APP_URL/domain routing

### 401/403 on mission actions
- Verify auth cookie and mission membership

### No real-time updates
- Check websocket connection indicator and backend logs

### Missing starmap data
- Run reset/reseed from Multiplayer panel

### Stale data after reconnect
- Confirm sync endpoint works and refresh map page if needed

---

← Previous: [Operational Workflows](Operational-Workflows) | Next: [Developer Flows and API](Developer-Flows-and-API) →
