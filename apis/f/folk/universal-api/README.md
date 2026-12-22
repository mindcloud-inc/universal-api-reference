# <img src="https://images.mindcloud.co/apps/icons/folk_1773330190832.png" alt="folk logo" width="28" height="28"> folk: Universal API

Manage contacts, companies, deals, notes, and reminders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/folk/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://folk.app
- **Vendor API docs:** https://developer.folk.app/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/folk/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in folk. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from folk. |
| [Get Company](actions/get-company.md) | read | Retrieves a specific company from folk. |
| [List Companies](actions/list-companies.md) | read | Retrieves a list of companies from folk. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in folk. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Custom Fields](actions/list-group-custom-fields.md) | read | Retrieves group custom fields for an entity type in folk. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in folk. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from folk. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a specific deal from folk. |
| [List Deals](actions/list-deals.md) | read | Retrieves a list of deals from folk. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in folk. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from folk. |

### Interactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Interaction](actions/create-interaction.md) | create | Creates an interaction for a person or company in folk. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in folk. |
| [Delete Note](actions/delete-note.md) | delete | Deletes an existing note from folk. |
| [Get Note](actions/get-note.md) | read | Retrieves a specific note from folk. |
| [List Notes](actions/list-notes.md) | read | Retrieves a list of notes from folk. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in folk. |

### People

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in folk. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from folk. |
| [Get Person](actions/get-person.md) | read | Retrieves a specific person from folk. |
| [List People](actions/list-people.md) | read | Retrieves a list of people from folk. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in folk. |

### Reminders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reminder](actions/create-reminder.md) | create | Creates a new reminder in folk. |
| [Delete Reminder](actions/delete-reminder.md) | delete | Deletes an existing reminder from folk. |
| [Get Reminder](actions/get-reminder.md) | read | Retrieves a specific reminder from folk. |
| [List Reminders](actions/list-reminders.md) | read | Retrieves a list of reminders from folk. |
| [Update Reminder](actions/update-reminder.md) | update | Updates an existing reminder in folk. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from folk. |
| [Get User](actions/get-user.md) | read | Retrieves a specific user from folk. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from folk. |

### Webhooks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in folk. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from folk. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a specific webhook from folk. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from folk. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in folk. |

