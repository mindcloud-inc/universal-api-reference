# <img src="https://images.mindcloud.co/apps/icons/s-msportal_1774285607018.png" alt="SMSPortal logo" width="28" height="28"> SMSPortal: Universal API

Send and manage SMS messages, replies, and delivery workflows through SMSPortal's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSPortal/latest
- **Category:** Marketing
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smsportal.com/
- **Vendor API docs:** https://docs.smsportal.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Balance](actions/retrieve-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSPortal/actions/retrieve-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Balance](actions/retrieve-balance.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Messages](actions/send-messages.md) | create |  |

