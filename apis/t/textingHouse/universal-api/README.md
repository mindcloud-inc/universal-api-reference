# <img src="https://images.mindcloud.co/apps/icons/texting-house_1775145881262.png" alt="TextingHouse logo" width="28" height="28"> TextingHouse: Universal API

Send SMS, track delivery, and monitor TextingHouse credit balance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/textingHouse/latest
- **Category:** Communication / Team Messaging
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.textinghouse.com/en/api-sms-http
- **Vendor API docs:** https://www.textinghouse.com/en/api-sms-http/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Status By API Message ID](actions/get-sms-status-by-api-message-id.md) | read | Retrieves TextingHouse SMS status by API message ID. |
| [Get SMS Status By Client Message ID](actions/get-sms-status-by-client-message-id.md) | read | Retrieves TextingHouse SMS status by client message ID. |
| [Send Commercial SMS](actions/send-commercial-sms.md) | create | Creates a commercial SMS in TextingHouse. |
| [Send Service SMS](actions/send-service-sms.md) | create | Creates a service SMS in TextingHouse. |
| [Send Test SMS To 999](actions/send-test-sms-to999.md) | create | Creates a test SMS to 999 in TextingHouse. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves the current TextingHouse credit balance. |

