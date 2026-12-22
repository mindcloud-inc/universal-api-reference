# <img src="https://images.mindcloud.co/apps/icons/laposta_1774888684329.png" alt="Laposta logo" width="28" height="28"> Laposta: Universal API

Manage subscribers, lists, campaigns, and newsletter data in Laposta

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/laposta/latest
- **Category:** Communication / Email Communications
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.laposta.org
- **Vendor API docs:** https://api.laposta.nl/doc/index.en.php

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laposta/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a custom field in Laposta. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing custom field from Laposta. |
| [Get Field](actions/get-field.md) | read | Retrieves a custom field from Laposta. |
| [List Fields](actions/list-fields.md) | read | Retrieves custom fields from Laposta. |
| [Update Field](actions/update-field.md) | update | Updates an existing custom field in Laposta. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Laposta. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from Laposta. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Laposta. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Laposta. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Laposta. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from Laposta. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Laposta. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from Laposta. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Laposta. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from Laposta. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Laposta. |

