# <img src="https://images.mindcloud.co/apps/icons/d7messaging_1774547699710.png" alt="D7 Messaging logo" width="28" height="28"> D7 Messaging: Universal API

D7 Messaging lets teams send SMS, OTP, WhatsApp, and Viber messages, fetch pricing, and track delivery/status through D7's messaging APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/d7Messaging/latest
- **Category:** Support / Contact Center
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://d7networks.com
- **Vendor API docs:** https://d7networks.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get SMS Pricing](actions/get-sms-pricing.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-sms-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Otp Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Get OTP Status](actions/get-otp-status.md) | read | Retrieves OTP status from D7 Messaging. |
| [Resend OTP](actions/resend-otp.md) | create | Resends a one-time password through D7 Messaging. |
| [Send OTP](actions/send-otp.md) | create | Sends a one-time password through D7 Messaging. |
| [Verify OTP](actions/verify-otp.md) | create | Verifies a one-time password in D7 Messaging. |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Status](actions/get-sms-status.md) | read | Retrieves SMS delivery status from D7 Messaging. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message through D7 Messaging. |

### Sms Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Pricing](actions/get-sms-pricing.md) | read | Retrieves SMS pricing from D7 Messaging. |

### Viber Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Viber Status](actions/get-viber-status.md) | read | Retrieves Viber delivery status from D7 Messaging. |
| [Send Viber Message](actions/send-viber-message.md) | create | Sends a Viber message through D7 Messaging. |

### Whatsapp Media

| Action | Operation | Description |
| --- | --- | --- |
| [Download WhatsApp Media](actions/download-whats-app-media.md) | read | Downloads WhatsApp media from D7 Messaging. |

### Whatsapp Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get WhatsApp Status](actions/get-whats-app-status.md) | read | Retrieves WhatsApp delivery status from D7 Messaging. |
| [Mark WhatsApp Message as Read](actions/mark-whats-app-message-as-read.md) | update | Marks a WhatsApp message as read in D7 Messaging. |
| [Send WhatsApp Audio Message](actions/send-whats-app-audio-message.md) | create | Sends a WhatsApp audio message through D7 Messaging. |
| [Send WhatsApp Authentication Template Message](actions/send-whats-app-authentication-template-message.md) | create | Sends a WhatsApp authentication template message through D7 Messaging. |
| [Send WhatsApp Carousel Template Message](actions/send-whats-app-carousel-template-message.md) | create | Sends a WhatsApp carousel template message through D7 Messaging. |
| [Send WhatsApp Contacts Message](actions/send-whats-app-contacts-message.md) | create | Sends a WhatsApp contacts message through D7 Messaging. |
| [Send WhatsApp Custom Template Message](actions/send-whats-app-custom-template-message.md) | create | Sends a WhatsApp custom template message through D7 Messaging. |
| [Send WhatsApp Document Message](actions/send-whats-app-document-message.md) | create | Sends a WhatsApp document message through D7 Messaging. |
| [Send WhatsApp Flows Template Message](actions/send-whats-app-flows-template-message.md) | create | Sends a WhatsApp flows template message through D7 Messaging. |
| [Send WhatsApp Generic Attachment Message](actions/send-whats-app-generic-attachment-message.md) | create | Sends a WhatsApp attachment message through D7 Messaging. |
| [Send WhatsApp Image Message](actions/send-whats-app-image-message.md) | create | Sends a WhatsApp image message through D7 Messaging. |
| [Send WhatsApp Interactive CTA URL Message](actions/send-whats-app-interactive-ctaurl-message.md) | create | Sends a WhatsApp interactive CTA URL message through D7 Messaging. |
| [Send WhatsApp Limited Time Offer Template Message](actions/send-whats-app-limited-time-offer-template-message.md) | create | Sends a WhatsApp limited-time offer template message through D7 Messaging. |
| [Send WhatsApp Location Message](actions/send-whats-app-location-message.md) | create | Sends a WhatsApp location message through D7 Messaging. |
| [Send WhatsApp Text Message](actions/send-whats-app-text-message.md) | create | Sends a WhatsApp text message through D7 Messaging. |
| [Send WhatsApp Video Message](actions/send-whats-app-video-message.md) | create | Sends a WhatsApp video message through D7 Messaging. |

