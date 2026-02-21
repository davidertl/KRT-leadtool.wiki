# Feature Guide

## Mission Workspace (Dashboard)
- Create mission
- Join mission by code (creates join request)
- Join public mission directly
- Leave mission (non-owner)
- Delete mission (owner)

## 3D Map / Situational Awareness
- Shared map with unit, contact, task, waypoint, and navigation overlays
- Live updates over websocket
- Focus/select workflows for rapid situational checks

## Groups
- Create/edit/delete groups
- Configure class type, color, VHF channel, ROE
- Assign/remove units

## Units
- Create ships/ground units with status/resources/ROE
- Update position, status, group
- View history and use undo where tracked

## Persons
- Manage people as unit type `person`
- Board/disembark via parent ship assignment
- Edit status, role, notes

## SPOTREP / Contacts
- File contact reports with IFF, threat, confidence
- Relative position entry (reference + bearing/range/elevation)
- Edit/deactivate/delete contacts
- Create task directly from SPOTREP

## Tasks
- Create/edit tasks with type, priority, ROE
- Assign to unit/group
- Link targets (contact/nav point/coordinates)
- Use schedule and dependency fields

## Operations
- Create operation with phase plan
- Manage operation phase and timer
- Set global ROE and per-entity overrides
- Add notes and debrief entries

## Comms (Quick Messages)
- Preset + custom messages
- Targeting modes: all, lead, system, unit, group
- System mode can auto-update unit status

## Event Log
- Auto + manual mission event timeline
- Filter by type, unit, time, and text
- Export CSV

## Bookmarks (POI)
- Save map coordinates with icon/name
- Private/shared toggle
- Click to focus map

## Multiplayer Panel
- View members and online users
- Join code, mission visibility toggle
- Join request accept/decline and role assignment
- Starmap reset/reseed controls (lead roles)

## Offline / Reconnect
- IndexedDB cache for degraded mode
- Delta sync endpoint on reconnect

---

← Previous: [Setup and Installation](Setup-and-Installation) | Next: [Operational Workflows](Operational-Workflows) →
