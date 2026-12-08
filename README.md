# Nuet Plugin

Nuet is the intelligent parent assistant that quietly keeps track of the family schedule, school events, daily action items, and life admin renewals in one place. Everything in hand. Less in your head.

## Capabilities

- **Household context**: View the household canonical IANA timezone, family members, children, schools, and granted domain permissions (`household_get_context`).
- **Today and Actions**: Retrieve a unified daily brief combining calendar events, due tasks, and due or overdue Life conditions (`today_get_brief`), and create, update, or remove tasks (`today_create_action`, `today_update_action`, `today_delete_action`).
- **Calendar**: List, inspect, create, update, and remove household calendar events across date ranges (`calendar_list_events`, `calendar_get_event`, `calendar_create_event`, `calendar_update_event`, `calendar_delete_event`).
- **Life and Obligations**: Manage tracked household entities (people, pets, vehicles, properties, subscriptions, insurance, documents), the icon on a person or asset, and recurring renewals or deadlines (`life_list_items`, `life_get_item`, `life_create_item`, `life_update_item`, `life_delete_item`, `life_set_avatar`, `life_create_condition`, `life_update_condition`, `life_delete_condition`).

## Authentication and Permissions

Nuet uses OAuth 2.1 with PKCE (`S256`) at `https://mcp.nuet.ai`. During authorization, you select your household and configure per-domain permissions (Calendar, Today & Actions, Life) as Read & write, Read only, or No access. You can revoke or change access at any time from your Nuet profile.

## Support and Privacy

- Website: https://www.nuet.ai/
- Privacy Policy: https://app.nuet.ai/privacy-policy.html
- Terms of Service: https://app.nuet.ai/terms-of-service.html
- Support: mailto:support@nuet.ai
