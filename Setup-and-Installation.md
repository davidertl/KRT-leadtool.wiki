# Setup and Installation

## Docker Installation (Recommended)

### Prerequisites
- Docker Engine + Docker Compose plugin
- Discord OAuth application
- Domain + DNS to your host

### Setup
1. Clone repository:
   - `git clone https://github.com/davidertl/KRT-leadtool.git`
   - `cd KRT-leadtool`
2. Create env file:
   - `cp example.env .env`
3. Fill required `.env` keys:
   - `APP_URL`, `DOMAIN`, `CERTBOT_EMAIL`
   - `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DISCORD_CALLBACK_URL`
   - `JWT_SECRET`, `SESSION_SECRET`
   - `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
   - `VALKEY_PASSWORD`
4. Start stack:
   - `docker compose up -d --build`
5. Verify:
   - `docker compose ps`
   - `curl -fsS http://localhost:3000/api/health`

First boot notes:
- Database schema/seed load from `postgres/init.sql` and `postgres/seed_stanton.sql`
- Nginx starts HTTP-only if no cert exists yet, then serves SSL once certs are available

## Local Development

### Backend
- `cd backend`
- `npm install`
- `npm run dev`

### Frontend
- `cd frontend`
- `npm install`
- `npm run dev`

Requirements:
- Running PostgreSQL + Valkey
- Correct environment variables for backend

## UI Navigation & Hotkeys

Top menu popup shortcuts:
- Alt+1 Operations
- Alt+2 Groups
- Alt+3 Units
- Alt+4 Persons
- Alt+5 SPOTREP
- Alt+6 Comms
- Alt+7 Tasks
- Alt+8 Event Log
- Alt+9 Multiplayer
- Alt+0 POI/Bookmarks

Window behavior:
- Drag, resize, minimize, close
- Global `Close All`
- Unit/person detail windows open from list interactions

---

← Previous: [Overview and Architecture](Overview-and-Architecture) | Next: [Feature Guide](Feature-Guide) →
