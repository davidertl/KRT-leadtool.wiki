# Overview and Architecture

## Overview

KRT-Leadtool is a browser-based command-and-control workspace for Star Citizen operations.
It combines mission management, shared 3D situational awareness, real-time synchronization, tasking, SPOTREP contact handling, operation phase control, quick communications, and debrief logging.

Primary flow:
1. Login with Discord
2. Create or join a mission
3. Open the map workspace
4. Build force structure (groups, units, persons)
5. Run operation workflows (contacts -> tasks -> comms -> event log -> debrief)

## Architecture

### Stack
- Frontend: React, Vite, Zustand, Three.js via react-three/fiber + drei
- Backend: Node.js, Express, Socket.IO
- Data: PostgreSQL (+ PostGIS), Valkey
- Auth: Discord OAuth2 (Passport) + JWT cookie auth
- Infra: Docker Compose, Nginx, Certbot
- Ops services in compose: Uptime Kuma, Watchtower

### Runtime model
- REST API for CRUD, initialization, exports, and sync
- Socket.IO for mission-room real-time updates
- IndexedDB cache + service worker for degraded/offline continuity
- Mission-centric data model across members, units, groups, tasks, contacts, operations, logs

### Roles & Permissions

Mission roles:
- `gesamtlead`: full mission control
- `gruppenlead`: scoped leadership (assigned groups)
- `teamlead`: limited operational actions + comms

Current behavior:
- UI has strong role gating
- Backend enforces mission membership on many list/create routes
- Some update/delete authorization paths are still being hardened

---

← Previous: [KRT‐Leadtool Wiki](KRT‐Leadtool-Wiki) | Next: [Setup and Installation](Setup-and-Installation) →
