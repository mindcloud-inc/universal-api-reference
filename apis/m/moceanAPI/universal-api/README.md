# <img src="https://images.mindcloud.co/apps/icons/mocean-api_1774969693972.png" alt="Mocean API logo" width="28" height="28"> Mocean API: Universal API

Send SMS and verification codes, run number lookups, place voice calls, and manage WhatsApp templates with Mocean API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moceanAPI/latest
- **Category:** Communication / Team Messaging
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://moceanapi.com
- **Vendor API docs:** https://moceanapi.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Hang Up Call](actions/hang-up-call.md) | update |  |
| [Voice Call Collect Digits](actions/voice-call-collect-digits.md) | create |  |
| [Voice Call Play Audio](actions/voice-call-play-audio.md) | create |  |
| [Voice Call Record Call](actions/voice-call-record-call.md) | create |  |
| [Voice Call Say Message](actions/voice-call-say-message.md) | create |  |
| [Voice Call Transfer](actions/voice-call-transfer.md) | create |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Download WhatsApp Rich Media](actions/download-whatsapp-rich-media.md) | read |  |
| [Get Message Status](actions/get-message-status.md) | read |  |
| [Resend Verify Code SMS](actions/resend-verify-code-sms.md) | create |  |
| [Resend Verify Code SMS With Lookup](actions/resend-verify-code-sms-with-lookup.md) | create |  |
| [Send Binary SMS](actions/send-binary-sms.md) | create |  |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create |  |
| [Send Flash SMS](actions/send-flash-sms.md) | create |  |
| [Send Scheduled SMS](actions/send-scheduled-sms.md) | create |  |
| [Send SMS](actions/send-sms.md) | create |  |
| [Send SMS With Delivery Report](actions/send-sms-with-delivery-report.md) | create |  |
| [Send Unicode SMS](actions/send-unicode-sms.md) | create |  |
| [Send Verify Code SMS](actions/send-verify-code-sms.md) | create |  |
| [Send Verify Code SMS With Lookup](actions/send-verify-code-sms-with-lookup.md) | create |  |
| [Send Verify Code Telegram](actions/send-verify-code-telegram.md) | create |  |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Request Async Number Lookup](actions/request-async-number-lookup.md) | read |  |
| [Request Number Lookup](actions/request-number-lookup.md) | read |  |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Pricing](actions/get-account-pricing.md) | read |  |
| [Get Number Lookup Pricing](actions/get-number-lookup-pricing.md) | read |  |
| [Get SMS Pricing](actions/get-sms-pricing.md) | read |  |
| [Get Verify Pricing](actions/get-verify-pricing.md) | read |  |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Download Recording](actions/download-recording.md) | read |  |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Check Verify Code](actions/check-verify-code.md) | read |  |
| [Get Balance](actions/get-balance.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create WhatsApp Template](actions/create-whatsapp-template.md) | create |  |
| [Delete WhatsApp Template](actions/delete-whatsapp-template.md) | delete |  |
| [Edit WhatsApp Template](actions/edit-whatsapp-template.md) | update |  |
| [Get WhatsApp Template](actions/get-whatsapp-template.md) | read |  |
| [List WhatsApp Templates](actions/list-whatsapp-templates.md) | read |  |

