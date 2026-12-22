# <img src="https://images.mindcloud.co/apps/icons/s-ms8io_1776111375010.png" alt="SMS8.io logo" width="28" height="28"> SMS8.io: Universal API

SMS8.io through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMS8io/latest
- **Category:** Communication / Team Messaging
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sms8.io/
- **Vendor API docs:** https://sms8.io/sms8-api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Message Status](actions/get-message-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMS8io/actions/get-message-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get DLR Status](actions/get-dlr-status.md) | read |  |
| [Get Message Status](actions/get-message-status.md) | read |  |
| [Send SMS](actions/send-sms.md) | create |  |

