# <img src="https://images.mindcloud.co/apps/icons/ebulk-sms_1774985090883.png" alt="EbulkSMS logo" width="28" height="28"> EbulkSMS: Universal API

Send SMS and WhatsApp messages, check balance, and track delivery

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ebulkSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ebulksms.com/
- **Vendor API docs:** https://www.ebulksms.com/pages/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves your EbulkSMS account balance. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key](actions/get-api-key.md) | read | Retrieves your EbulkSMS API key. |

### Sms Delivery Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Delivery Reports](actions/get-sms-delivery-reports.md) | read | Retrieves SMS delivery reports from EbulkSMS. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS with EbulkSMS. |

### Whatsapp Delivery Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get WhatsApp Delivery Reports](actions/get-whatsapp-delivery-reports.md) | read | Retrieves WhatsApp delivery reports from EbulkSMS. |

