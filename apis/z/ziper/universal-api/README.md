# <img src="https://images.mindcloud.co/apps/icons/ziper_1776802608132.png" alt="Ziper logo" width="28" height="28"> Ziper: Universal API

Send WhatsApp messages and manage Ziper API access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ziper/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ziper.io
- **Vendor API docs:** https://documenter.getpostman.com/view/2881191/VUqmvyob

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get QR Code](actions/get-qr-code.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziper/actions/get-qr-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Buttons](actions/send-buttons.md) | create | Sends a WhatsApp button message with Ziper. |
| [Send List And Sections](actions/send-list-and-sections.md) | create | Sends a WhatsApp list message with sections using Ziper. |
| [Send Location](actions/send-location.md) | create | Sends a WhatsApp location message with Ziper. |
| [Send Simple Text](actions/send-simple-text.md) | create | Sends a plain text WhatsApp message with Ziper. |
| [Send Template Buttons](actions/send-template-buttons.md) | create | Sends a WhatsApp template-button message with Ziper. |
| [Send VCard](actions/send-v-card.md) | create | Sends a WhatsApp vCard message with Ziper. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a WhatsApp login QR code from Ziper. |

