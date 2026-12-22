# <img src="https://images.mindcloud.co/apps/icons/s-msvio_1776111383536.png" alt="SMSVio logo" width="28" height="28"> SMSVio: Universal API

SMSVio API wrapper for SMS messaging and account balance checks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSVio/latest
- **Category:** Communication / Team Messaging
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smsvio.cz/
- **Vendor API docs:** https://www.smsvio.cz/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Credits](actions/get-account-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSVio/actions/get-account-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete SMS](actions/delete-sms.md) | delete |  |
| [Get Account Credits](actions/get-account-credits.md) | read |  |
| [Get SMS Details](actions/get-sms-details.md) | read |  |
| [Send SMS](actions/send-sms.md) | create |  |
| [Send SMS to Multiple Numbers](actions/send-sms-to-multiple-numbers.md) | create |  |

