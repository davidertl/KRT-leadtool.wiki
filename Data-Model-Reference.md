# Data Model Reference

Source of truth: `postgres/init.sql`

## Key Enums

- `class_type`: SAR, POV, FIGHTER, MINER, TRANSPORT, RECON, LOGISTICS, CUSTOM
- `unit_status`: boarding, ready_for_takeoff, on_the_way, arrived, ready_for_orders, in_combat, heading_home, damaged, disabled
- `user_role`: admin, leader, member
- `mission_role`: gesamtlead, gruppenlead, teamlead
- `roe_preset`: aggressive, fire_at_will, fire_at_id_target, self_defence, dnf
- `iff_class`: friendly, hostile, neutral, unknown
- `threat_level`: none, low, medium, high, critical
- `task_priority`: low, normal, high, critical
- `task_status`: pending, assigned, in_progress, completed, cancelled
- `task_type`: custom, escort, intercept, recon, pickup, dropoff, hold, patrol, screen, qrf, rescue, repair, refuel, medevac, supply_run, move
- `op_phase`: planning, briefing, phase_1, phase_2, phase_3, phase_4, extraction, debrief, complete
- `event_type`: contact, kill, loss, rescue, task_update, position_report, intel, login, logout, phase_change, phase_created, phase_deleted, op_created, roe_changed, status_change, alert, custom

## Core Entity Relationships

- `users` 1..n `missions` via `missions.owner_id`
- `users` n..m `missions` via `mission_members`
- `missions` 1..n `groups`
- `missions` 1..n `units`
- `groups` 1..n `units` (`group_id`)
- `units` self-reference for person aboard relation (`parent_unit_id`)
- `missions` 1..n `contacts`, `tasks`, `event_log`, `quick_messages`, `bookmarks`, `operations`
- `operations` 1..n `operation_phases`, `operation_roe`, `operation_notes`
- `tasks.phase_id` -> `operation_phases.id`

## Main Tables (Developer Summary)

## Identity and membership
- `users`
- `missions`
- `mission_members` (role + mission_role + assigned_group_ids)
- `join_requests`

## Tactical state
- `groups`
- `units`
- `waypoints`
- `status_history`
- `contacts`
- `tasks`

## Ops timeline and comms
- `operations`
- `operation_phases`
- `operation_roe`
- `operation_notes`
- `event_log`
- `quick_messages`
- `bookmarks`

## Navigation and assets
- `star_systems`
- `celestial_bodies`
- `navigation_points`
- `jump_edges`
- `ship_images`

## Timestamps and triggers

- Many tables include `created_at` and `updated_at`.
- Trigger function `update_updated_at()` keeps `updated_at` current on UPDATE.

## Common Query Keys / Index Intent

- Mission-scoped listing heavily relies on `mission_id` indexes.
- Time-series views rely on descending time indexes (`event_log`, `status_history`, `quick_messages`).
- Route planning uses nav point and edge indexes.

## Important Modeling Notes

- Persons are first-class rows in `units` (`unit_type='person'`).
- Group assignment is nullable to allow ungrouped units.
- Mission-role permissions are persisted in `mission_members` and should drive authorization.

---

← Previous: [WebSocket Event Contracts](WebSocket-Event-Contracts) | Next: [Permission Matrix](Permission-Matrix) →
