# Nuet Plugin

Nuet is the intelligent parent assistant that quietly keeps track of the family schedule, school events, daily action items, and life admin renewals in one place. Everything in hand. Less in your head.

## Requirements and Setup

- **Account required**: An active Nuet account (created in the Nuet iOS or Android app) on an active Nuet plan.
- **Endpoint**: Remote Streamable HTTP MCP server at `https://mcp.nuet.ai/mcp`.
- **Connect**: Install the plugin or add the `nuet` connector in your assistant, then sign in with your Nuet account and approve access during the OAuth prompt.

## Capabilities

- **Household context**: View your household canonical IANA timezone, family members, children, schools, and active domain permissions (`household_get_context`).
- **Today and Tasks**: Retrieve a unified daily brief combining today's calendar events, due tasks, and due or overdue Life renewals (`today_get_brief`), manage standalone, recurring, and entity-linked tasks (`task_list`, `task_create`, `task_update`, `task_complete`, `task_dismiss`), and create, update, or remove action items (`today_create_action`, `today_update_action`, `today_delete_action`).
- **Calendar**: List, inspect, create, update, and remove household calendar events across date ranges (`calendar_list_events`, `calendar_get_event`, `calendar_create_event`, `calendar_update_event`, `calendar_delete_event`).
- **Life and Obligations**: Manage tracked household entities (people, pets, vehicles, properties, and obligations such as insurance, subscriptions, utilities, licences, and memberships), set an avatar or icon on anything tracked in Life, and track recurring renewals or deadlines (`life_list_items`, `life_get_item`, `life_create_item`, `life_update_item`, `life_delete_item`, `life_set_avatar`, `life_create_condition`, `life_update_condition`, `life_delete_condition`).

## Included Skills

- **`morning-brief`**: Summarizes today's household schedule, due action items, and upcoming or overdue Life renewals in your household timezone.
- **`family-logistics`**: Coordinates family calendar schedules, school events, and event-linked preparation tasks across date ranges.
- **`life-admin`**: Tracks household entities and recurring renewals or deadlines across people, pets, vehicles, properties, and obligations.

## Example Prompts

- "What does our day look like today?"
- "What is on our family calendar for the next 7 days?"
- "Add a reminder for tomorrow to sign the school field trip consent form."
- "When does our passport, vehicle check, or home insurance next come up for renewal?" (Requires Life access enabled in the Nuet app.)

## Authentication, Permissions, and Data Handling

Nuet uses OAuth 2.1 with PKCE (`S256`) at `https://mcp.nuet.ai`. When you approve access on the web consent screen, **Calendar** and **Today & Actions** start at **Read & write**, while **Life** starts at **No access** by default.

You can set per-domain permissions (**Read & write**, **Read only**, or **No access** for Calendar, Today, and Life) or disconnect an assistant at any time in the Nuet app under **Profile > Connected assistants**.

Tools only return structured household schedule, task, and Life records permitted by your active scopes, with sensitive identity and financial numbers masked. Raw inbox messages are not exposed through this connector.

## Support and Privacy

- Guide & setup: https://www.nuet.ai/mcp/
- Website: https://www.nuet.ai/
- Privacy Policy: https://app.nuet.ai/privacy-policy.html
- Terms of Service: https://app.nuet.ai/terms-of-service.html
- Support: mailto:support@nuet.ai
