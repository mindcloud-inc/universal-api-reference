# <img src="https://images.mindcloud.co/apps/icons/sync-mate_1775674549511.png" alt="SyncMate logo" width="28" height="28"> SyncMate: Universal API

Send automated WhatsApp messages and alerts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/syncMate/latest
- **Category:** Marketing
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://assistro.co/
- **Vendor API docs:** https://assistro.co/user-guide/developer-guide/connect-your-custom-app-with-syncmate/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Connection](actions/check-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/check-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Check Connection](actions/check-connection.md) | read |  |
| [Check WhatsApp Number](actions/check-whats-app-number.md) | read |  |
| [Connect WhatsApp Session](actions/connect-whats-app-session.md) | create |  |
| [Disconnect WhatsApp Session](actions/disconnect-whats-app-session.md) | delete |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Participants](actions/get-group-participants.md) | read |  |
| [Get Groups](actions/get-groups.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Bulk Message](actions/send-bulk-message.md) | create |  |
| [Send Message To A Channel/Newsletter Via SyncMate](actions/send-message-to-a-channel-newsletter-via-sync-mate.md) | create |  |
| [Send Single Message](actions/send-single-message.md) | create |  |
| [Send WhatsApp Group Message Via SyncMate](actions/send-whats-app-group-message-via-sync-mate.md) | create |  |

