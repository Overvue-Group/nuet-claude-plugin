---
name: morning-brief
description: Summarize today's household calendar events, due action items, and upcoming life admin renewals in the household timezone.
---

# Morning Brief

Provides a calm, structured daily summary for the household using Nuet tools.

## Available Tools

- `household_get_context`: Returns the household canonical IANA timezone, family members, children, schools, and granted domain permissions.
- `today_get_brief`: Returns today's calendar events, due action items, and due or overdue Life conditions for the target date.
- `today_create_action` / `today_update_action`: Creates or updates follow-up tasks or completion states when requested by the user.

## Workflow Guidelines

1. Retrieve household context and today's brief in the household canonical timezone.
2. Group items clearly into today's schedule, actions due today, and upcoming or overdue renewals.
3. Present information with calm, concise clarity so the parent sees what needs attention today at a glance.
