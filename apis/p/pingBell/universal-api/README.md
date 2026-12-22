# <img src="https://mindcloud.imgix.net/apps/icons/ping-bell_1774277523448.png" alt="PingBell logo" width="28" height="28"> PingBell: Universal API

List PingBells and send team notifications

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pingBell/latest
- **Category:** Communication / Team Messaging
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pingbell.io/
- **Vendor API docs:** https://pingbell.io/docs/pingbell-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List PingBells](actions/list-pingbells.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pingBell/actions/list-pingbells/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Send Notification](actions/send-notification.md) | create | Creates a notification for a specific PingBell. |

### Pingbell

| Action | Operation | Description |
| --- | --- | --- |
| [List PingBells](actions/list-pingbells.md) | read | Retrieves PingBells from your PingBell account. |

