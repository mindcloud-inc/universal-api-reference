# <img src="https://images.mindcloud.co/apps/icons/pusher_1774361394311.png" alt="Pusher logo" width="28" height="28"> Pusher: Universal API

Pusher Channels is a realtime messaging platform for publishing events to channels and reading channel and user state through the Channels HTTP API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pusher/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pusher.com/
- **Vendor API docs:** https://pusher.com/docs/channels/library_auth_reference/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Channels](actions/list-channels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pusher/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves channel details from Pusher. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from Pusher. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Batch Events](actions/trigger-batch-events.md) | create | Triggers multiple events in Pusher. |
| [Trigger Event](actions/trigger-event.md) | create | Triggers an event in Pusher. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Channel Users](actions/list-channel-users.md) | read | Retrieves users from a Pusher presence channel. |
| [Terminate User Connections](actions/terminate-user-connections.md) | delete | Terminates a user's connections in Pusher. |

