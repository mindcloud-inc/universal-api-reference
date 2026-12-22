# <img src="https://images.mindcloud.co/apps/icons/id3vao9p9s-logos_1775069336784.png" alt="Authkey logo" width="28" height="28"> Authkey: Universal API

Send and verify messages across SMS, voice, email, and WhatsApp

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/authkey/latest
- **Category:** Support / Contact Center
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://authkey.io
- **Vendor API docs:** https://authkey.io/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/authkey/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves the current account balance from Authkey. |

### Email Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email From Template](actions/send-email-from-template.md) | create | Sends a templated email through Authkey. |

### Messaging Event

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Email Event](actions/trigger-email-event.md) | create | Triggers an email event in Authkey. |
| [Trigger Messaging Event By Mobile](actions/trigger-messaging-event-by-mobile.md) | create | Triggers a messaging event for a mobile number in Authkey. |
| [Trigger Messaging Event By Mobile And Email](actions/trigger-messaging-event-by-mobile-and-email.md) | create | Triggers a messaging event by mobile and email in Authkey. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send International SMS](actions/send-international-sms.md) | create | Sends an international SMS through Authkey. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message through Authkey. |
| [Send SMS And Voice In Parallel](actions/send-sms-and-voice-in-parallel.md) | create | Sends SMS and voice messages in parallel through Authkey. |
| [Send SMS From Template](actions/send-sms-from-template.md) | create | Sends an SMS from a template in Authkey. |
| [Send SMS From Template (POST)](actions/send-sms-from-template-post.md) | create | Sends an SMS from a template in Authkey. |
| [Send SMS (POST)](actions/send-sms-post.md) | create | Sends an SMS message through Authkey. |
| [Send SMS With Voice Fallback](actions/send-sms-with-voice-fallback.md) | create | Sends an SMS with voice fallback through Authkey. |
| [Send Unicode SMS](actions/send-unicode-sms.md) | create | Sends a Unicode SMS message through Authkey. |

### Two-factor Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Start 2FA Session](actions/start2fa-session.md) | create | Starts a 2FA session in Authkey. |
| [Verify 2FA OTP](actions/verify2fa-otp.md) | create | Verifies a 2FA OTP in Authkey. |

### Voice Call

| Action | Operation | Description |
| --- | --- | --- |
| [Send Voice Call](actions/send-voice-call.md) | create | Sends a voice call through Authkey. |
| [Send Voice Call From Template](actions/send-voice-call-from-template.md) | create | Sends a templated voice call through Authkey. |
| [Send Voice With SMS Fallback](actions/send-voice-with-sms-fallback.md) | create | Sends a voice call with SMS fallback through Authkey. |

### Whatsapp Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send WhatsApp Media Template](actions/send-whats-app-media-template.md) | create | Sends a WhatsApp media template through Authkey. |
| [Send WhatsApp Media Template (POST)](actions/send-whats-app-media-template-post.md) | create | Sends a WhatsApp media template through Authkey. |
| [Send WhatsApp Template Message](actions/send-whats-app-template-message.md) | create | Sends a WhatsApp template message through Authkey. |
| [Send WhatsApp Template Message (POST)](actions/send-whats-app-template-message-post.md) | create | Sends a WhatsApp template message through Authkey. |

