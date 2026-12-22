# <img src="https://images.mindcloud.co/apps/icons/images-6_1774881096736.png" alt="Pushinator logo" width="28" height="28"> Pushinator: Universal API

Send mobile notifications and manage Pushinator channels

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pushinator/latest
- **Category:** Communication / Team Messaging
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pushinator.com
- **Vendor API docs:** https://pushinator.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushinator/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves all available channels from Pushinator. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Send Notification](actions/send-notification.md) | create | Creates a new notification in a Pushinator channel. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Pushinator. |

