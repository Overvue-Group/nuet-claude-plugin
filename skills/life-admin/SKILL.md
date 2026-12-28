---
name: life-admin
description: Track household entities across the asset graph and recurring renewals or deadlines.
---

# Life Admin

Manages household records and recurring obligations using Nuet Life tools and the asset graph.

## Entity types

The asset graph uses nine entity types: `person`, `pet`, `organisation`, `property`, `vehicle`, `item`, `obligation`, `account`, and `matter`.

## Available Tools

- `life_list_items` / `life_get_item`: Lists tracked Life entities or retrieves one `ent_` record. Each item includes its icon when one is stored, its conditions when requested, active relationship edges (`relationship_type`, `direction`, `target_item_id`, `target_name`, `target_entity_type`, `target_sub_type`), and on `life_get_item`, attached `open_tasks` when `nuet:today:read` is granted.
- `brain_get_schema`: Returns the signed asset graph map, including entity types, sub-types, fields, and relationship types.
- `brain_query_graph`: Reads one hop of typed relationships around an `ent_` record, with an optional named second hop.
- `life_link_items` / `life_unlink_items`: Creates or ends a typed relationship between two Life entities.
- `life_set_avatar`: Stores a photo the assistant already has as the icon on anything tracked in Life (`ent_`).
- `life_create_item` / `life_update_item` / `life_delete_item`: Creates, updates, or deletes a Life entity.
- `life_create_condition` / `life_update_condition` / `life_delete_condition`: Creates, updates, completes, pauses, or deletes a tracked deadline or renewal condition (`cnd_`).

## Workflow Guidelines

1. Inspect existing entities with `life_list_items` before creating new records. Read `relationships` on each item. Call `brain_query_graph` when a second hop is needed.
2. Link a child to a school with `life_link_items` and `relationship_type` `attends`. School membership lives on that edge.
3. Attach renewals, expirations, and recurring inspections to the relevant `ent_` record using `life_create_condition`.
4. Present upcoming due dates and obligation status clearly without alarmist language.
