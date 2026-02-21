# Deployment Profiles and Environment

This page documents practical profile guidance and environment variable responsibilities.

Source of truth:
- `example.env`
- `docker-compose.yml`
- backend runtime config (`backend/src/app.js`, auth/session modules)

## Deployment Profiles

## Local Dev

- Backend: `npm run dev`
- Frontend: `npm run dev`
- Services: local Postgres + Valkey (or compose-backed)
- Typical CORS origin: Vite dev URL

## Docker Compose (Single Host)

- Start: `docker compose up -d --build`
- Includes Nginx, backend, frontend build container, Postgres, Valkey, Certbot, Watchtower, Uptime Kuma
- Nginx entrypoint handles HTTP-only boot vs SSL mode based on cert presence

## Production Notes

- Set explicit secrets (`JWT_SECRET`, `SESSION_SECRET`, DB/Valkey credentials)
- Lock down environment and repository secret handling
- Review high-impact admin endpoints and role policies before exposure

## Environment Variables by Domain

## General
- `NODE_ENV`
- `APP_URL`
- `APP_PORT`

## PostgreSQL
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_DB`
- `POSTGRES_HOST`
- `POSTGRES_PORT`

## Valkey
- `VALKEY_HOST`
- `VALKEY_PORT`
- `VALKEY_PASSWORD`

## Discord OAuth
- `DISCORD_CLIENT_ID`
- `DISCORD_CLIENT_SECRET`
- `DISCORD_CALLBACK_URL`

## JWT / Session
- `JWT_SECRET`
- `JWT_EXPIRY`
- `SESSION_SECRET`

## TLS / Domain
- `DOMAIN`
- `CERTBOT_EMAIL`

## Watchtower / Registry
- `WATCHTOWER_REPO_USER`
- `WATCHTOWER_REPO_PASS`

## Monitoring / Backup
- `UPTIME_KUMA_PORT`
- `STATUS_DOMAIN`
- `BACKUP_RETENTION_DAYS`
- `BACKUP_DIR`

## Variable Handling Guidance

- Keep `.env` out of version control.
- Rotate secrets on compromise suspicion.
- Prefer separate env files/secret stores per environment (dev/staging/prod).
- Validate required variables at startup for production deployments.

## Smoke Checks After Deploy

1. `docker compose ps`
2. `/api/health` returns healthy/degraded with clear service status
3. Discord login callback succeeds
4. Mission load + websocket connect + basic mutation broadcast works

---

← Previous: [Permission Matrix](Permission-Matrix) | Next: [Security Hardening Status](Security-Hardening-Status) →
