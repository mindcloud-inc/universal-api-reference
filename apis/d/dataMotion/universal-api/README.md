# <img src="https://images.mindcloud.co/apps/icons/favicon-datamotion-com-48x48_1778082701831.png" alt="DataMotion logo" width="28" height="28"> DataMotion: Universal API

DataMotion Secure Message Delivery lets teams send, track, and retract encrypted secure messages through DataMotion's hosted delivery API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataMotion/latest
- **Category:** Communication / Email Communications
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://datamotion.com/
- **Vendor API docs:** https://datamotion.com/guide-to-secure-message-delivery-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Track Secure Message](actions/track-secure-message.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataMotion/actions/track-secure-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string"
  }
}'
```

## Actions (3)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Retract Secure Message](actions/retract-secure-message.md) | delete | Retracts a previously sent secure message in DataMotion. |
| [Send Secure Message](actions/send-secure-message.md) | create | Sends a secure message through DataMotion. |

### Message Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Track Secure Message](actions/track-secure-message.md) | read | Retrieves secure message tracking details from DataMotion. |

