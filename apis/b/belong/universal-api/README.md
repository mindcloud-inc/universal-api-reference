# <img src="https://images.mindcloud.co/apps/icons/belongnet_1775573831695.jpeg" alt="Belong logo" width="28" height="28"> Belong: Universal API

Belong is a token-gated events, memberships, and venue engagement platform with APIs for events, hubs, notes, addresses, QR pass workflows, and on-chain collection flows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/belong/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://belong.net
- **Vendor API docs:** https://api.belong.net/api/v3/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Profile](actions/get-current-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/belong/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Search Address Suggestions](actions/search-address-suggestions.md) | read | Finds address suggestions in Belong by search text. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Belong by ID or slug. |
| [List Events](actions/list-events.md) | read | Retrieves all available events from Belong. |
| [Search Nearby Events](actions/search-nearby-events.md) | read | Finds nearby events in Belong by coordinates. |

### Hub

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hub](actions/get-hub.md) | read | Retrieves a hub from Belong by ID or slug. |
| [List Hubs](actions/list-hubs.md) | read | Retrieves all available hubs from Belong. |
| [List Related Hubs](actions/list-related-hubs.md) | read | Retrieves related hubs from Belong by hub ID or slug. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Note](actions/get-note.md) | read | Retrieves a note from Belong by ID. |
| [List Notes](actions/list-notes.md) | read | Retrieves all note entries from Belong. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Profile](actions/get-current-user-profile.md) | read | Retrieves the current user profile from Belong. |

