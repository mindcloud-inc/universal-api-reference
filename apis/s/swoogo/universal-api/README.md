# <img src="https://images.mindcloud.co/apps/icons/swoogo_1791589994893.png" alt="Swoogo logo" width="28" height="28"> Swoogo: Universal API

Manage events, registrants, sessions, and attendance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/swoogo/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://swoogo.events/
- **Vendor API docs:** https://swoogo.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swoogo/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (4)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Update Registrant Contact ID](actions/update-registrant-contact-id.md) | update |  |

### Registrant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Registrant](actions/get-registrant.md) | read |  |
| [List Registrants](actions/list-registrants.md) | read |  |

