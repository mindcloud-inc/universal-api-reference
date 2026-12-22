# <img src="https://images.mindcloud.co/apps/icons/favicon-d7networks-com-48x48_1778172785161.png" alt="D7 Networks logo" width="28" height="28"> D7 Networks: Universal API

D7 Networks provides APIs for SMS, OTP verification, WhatsApp, Viber, and number lookup messaging workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/d7Networks/latest
- **Category:** Support / Contact Center
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://d7networks.com/
- **Vendor API docs:** https://d7networks.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get SMS Pricing](actions/get-sms-pricing.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message with D7 Networks. |

### Otp

| Action | Operation | Description |
| --- | --- | --- |
| [Resend OTP](actions/resend-otp.md) | create | Resends a one-time password with D7 Networks. |
| [Send OTP](actions/send-otp.md) | create | Sends a one-time password with D7 Networks. |

### Otp Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get OTP Status](actions/get-otp-status.md) | read | Retrieves OTP verification status from D7 Networks. |

### Otp Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify OTP](actions/verify-otp.md) | create | Verifies a one-time password with D7 Networks. |

### Phone Number Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Number Lookup Status](actions/get-number-lookup-status.md) | read | Retrieves number lookup status from D7 Networks. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Pricing](actions/get-sms-pricing.md) | read | Retrieves SMS pricing details from D7 Networks. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Message Status](actions/get-sms-message-status.md) | read | Retrieves SMS delivery status from D7 Networks. |

### Viber Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Viber Message](actions/send-viber-message.md) | create | Sends a Viber message with D7 Networks. |

### Viber Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Viber Message Status](actions/get-viber-message-status.md) | read | Retrieves Viber message status from D7 Networks. |

### Whatsapp Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send WhatsApp Text Message](actions/send-whats-app-text-message.md) | create | Sends a WhatsApp text message with D7 Networks. |

### Whatsapp Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get WhatsApp Message Status](actions/get-whats-app-message-status.md) | read | Retrieves WhatsApp message status from D7 Networks. |

