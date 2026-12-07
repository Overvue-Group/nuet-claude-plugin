---
name: life-admin
description: Track household entities (people, pets, vehicles, properties, policies, documents) and recurring renewals or deadlines.
---

# Life Admin

Manages household records, documents, and recurring obligations or renewals using Nuet Life tools.

## Available Tools

- `life_list_items` / `life_get_item`: Lists tracked Life entities by category or retrieves full details and conditions for an `ent_` identifier. Each record includes its icon when one is stored.
- `life_set_avatar`: Stores a photo the assistant already has as the icon on a Life person or asset (`ent_`).
- `life_create_item` / `life_update_item` / `life_delete_item`: Creates, updates, or deletes a Life entity.
- `life_create_condition` / `life_update_condition` / `life_delete_condition`: Creates, updates, completes, pauses, or deletes a tracked deadline or renewal condition (`cnd_`).

## Workflow Guidelines

1. Inspect existing entities with `life_list_items` before creating new records to avoid duplicates.
2. Attach renewals, expirations, and recurring inspections to the relevant `ent_` record using `life_create_condition`.
3. Present upcoming due dates and obligation status clearly without alarmist language.
