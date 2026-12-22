# <img src="https://images.mindcloud.co/apps/icons/ticket-generator_1774909503190.png" alt="Ticket Generator logo" width="28" height="28"> Ticket Generator: Universal API

Ticket Generator helps teams generate secure event tickets with QR codes, ticket images, and direct delivery through its API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ticketGenerator/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ticket-generator.com
- **Vendor API docs:** https://apis.ticket-generator.com/client/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Event Details](actions/get-event-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketGenerator/actions/get-event-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Details](actions/get-event-details.md) | read | Retrieves active event details and ticket categories from Ticket Generator. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket QR Data](actions/create-ticket-qr-data.md) | create | Creates ticket QR code data and ticket ID in Ticket Generator. |
| [Create Ticket URL](actions/create-ticket-url.md) | create | Creates a QR code ticket URL in Ticket Generator. |
| [Send Ticket](actions/send-ticket.md) | create | Sends a ticket by email, SMS, or WhatsApp in Ticket Generator. |

