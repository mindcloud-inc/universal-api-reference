# <img src="https://images.mindcloud.co/apps/icons/http-sms_1776178645659.png" alt="httpSMS logo" width="28" height="28"> httpSMS: Universal API

Send, receive, and automate SMS with Android phones

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/httpSMS/latest
- **Category:** Communication / Team Messaging
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://httpsms.com
- **Vendor API docs:** https://api.httpsms.com/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/httpSMS/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "contact": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (1)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read |  |

