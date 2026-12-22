# <img src="https://images.mindcloud.co/apps/icons/favicon_1775481859052.png" alt="Realcrux logo" width="28" height="28"> Realcrux: Universal API

Realcrux is a Sendcrux-powered cold email outreach and deliverability platform for managing mailing lists, campaigns, and outreach workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/realcrux/latest
- **Category:** Communication / Email Communications
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.realcrux.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Mail Lists](actions/list-mail-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/list-mail-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mail List](actions/get-mail-list.md) | read |  |
| [List Mail Lists](actions/list-mail-lists.md) | read |  |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Subscriber](actions/delete-subscriber.md) | delete |  |
| [Find Subscriber By Email](actions/find-subscriber-by-email.md) | read |  |
| [Upsert Subscriber](actions/upsert-subscriber.md) | create |  |

