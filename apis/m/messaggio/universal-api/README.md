# <img src="https://images.mindcloud.co/apps/icons/favicon-7_1775072706393.png" alt="Messaggio logo" width="28" height="28"> Messaggio: Universal API

Messaggio is a multichannel messaging platform for SMS and Viber delivery.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/messaggio/latest
- **Category:** Support / Contact Center
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://messaggio.com/
- **Vendor API docs:** https://messaggio.com/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Credentials](actions/validate-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messaggio/actions/validate-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Flash Call Code](actions/send-flash-call-code.md) | create | Creates a flash call code in Messaggio. |
| [Send SMS Text](actions/send-sms-text.md) | create | Creates an SMS text message in Messaggio. |
| [Send Telegram Media + Button](actions/send-telegram-media-button.md) | create | Creates a Telegram media message with a button in Messaggio. |
| [Send Telegram OTP](actions/send-telegram-otp.md) | create | Creates a Telegram OTP message in Messaggio. |
| [Send Viber Image](actions/send-viber-image.md) | create | Creates a Viber image message in Messaggio. |
| [Send Viber Text](actions/send-viber-text.md) | create | Creates a Viber text message in Messaggio. |
| [Send Viber Text + Button](actions/send-viber-text-button.md) | create | Creates a Viber text message with a button in Messaggio. |
| [Send Viber Text + Image + Button](actions/send-viber-text-image-button.md) | create | Creates a Viber image message with a button in Messaggio. |
| [Send VKontakte Text](actions/send-vkontakte-text.md) | create | Creates a VKontakte text message in Messaggio. |
| [Send WhatsApp Audio](actions/send-whatsapp-audio.md) | create | Creates a WhatsApp audio message in Messaggio. |
| [Send WhatsApp Contact](actions/send-whatsapp-contact.md) | create | Creates a WhatsApp contact message in Messaggio. |
| [Send WhatsApp Document](actions/send-whatsapp-document.md) | create | Creates a WhatsApp document message in Messaggio. |
| [Send WhatsApp Image](actions/send-whatsapp-image.md) | create | Creates a WhatsApp image message in Messaggio. |
| [Send WhatsApp Location](actions/send-whatsapp-location.md) | create | Creates a WhatsApp location message in Messaggio. |
| [Send WhatsApp Sticker](actions/send-whatsapp-sticker.md) | create | Creates a WhatsApp sticker message in Messaggio. |
| [Send WhatsApp Template](actions/send-whatsapp-template.md) | create | Creates a WhatsApp template message in Messaggio. |
| [Send WhatsApp Text](actions/send-whatsapp-text.md) | create | Creates a WhatsApp text message in Messaggio. |
| [Send WhatsApp Video](actions/send-whatsapp-video.md) | create | Creates a WhatsApp video message in Messaggio. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Credentials](actions/validate-credentials.md) | read | Validates stored Messaggio credentials against the bulk API. |

