# <img src="https://images.mindcloud.co/apps/icons/askhandle_1775248217358.png" alt="AskHandle logo" width="28" height="28"> AskHandle: Universal API

Manage AskHandle chat rooms, messages, leads, widgets, keyword notifications, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/askhandle/latest
- **Category:** Support / Ticketing
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.askhandle.com/
- **Vendor API docs:** https://dashboard.askhandle.com/api/v1/docs/api_reference.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Rooms](actions/list-rooms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/askhandle/actions/list-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (16)

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a new room in AskHandle. |
| [List Rooms](actions/list-rooms.md) | read | Retrieves room records from your AskHandle account. |
| [Retrieve Room](actions/retrieve-room.md) | read | Retrieves one AskHandle room by label. |
| [Update Room](actions/update-room.md) | update | Updates an existing AskHandle room by label. |
| [Update Room Field](actions/update-room-field.md) | update | Updates one AskHandle room field by label. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves lead records from your AskHandle account. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in an AskHandle room. |
| [List Messages](actions/list-messages.md) | read | Retrieves message records from your AskHandle account. |
| [Retrieve Message](actions/retrieve-message.md) | read | Retrieves one AskHandle message by UUID. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Keyword Notifications](actions/list-keyword-notifications.md) | read | Retrieves keyword notifications from your AskHandle account. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in AskHandle. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing AskHandle webhook by UUID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook records from your AskHandle account. |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read | Retrieves one AskHandle webhook by UUID. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing AskHandle webhook by UUID. |
| [Update Webhook Field](actions/update-webhook-field.md) | update | Updates one AskHandle webhook field by UUID. |

