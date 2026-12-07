---
name: family-logistics
description: Coordinate family calendar schedules, school events, and event-linked preparation tasks across date ranges.
---

# Family Logistics

Coordinates household schedules, school events, and preparation tasks across the week or month using Nuet calendar and Today tools.

## Available Tools

- `household_get_context`: Returns household members, children, schools, and canonical IANA timezone.
- `calendar_list_events` / `calendar_get_event`: Queries household events across a date range or inspects full details for an `evt_` identifier.
- `calendar_create_event` / `calendar_update_event` / `calendar_delete_event`: Creates, updates, or deletes household calendar events.
- `today_create_action` / `today_update_action` / `today_delete_action`: Manages preparation tasks and reminders linked to events.

## Workflow Guidelines

1. Resolve dates and times in the household canonical IANA timezone.
2. When checking for conflicts or planning a week, list events across the requested date window and identify associated family members or children.
3. Confirm destructive changes (updating or deleting existing events or tasks) with the user before applying them.
