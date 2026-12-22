# <img src="https://images.mindcloud.co/apps/icons/images_1773936192812.png" alt="Sympla logo" width="28" height="28"> Sympla: Universal API

Access Sympla organizer data including events, orders, participants, check-ins, and affiliates via the public organizer API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sympla/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sympla.com.br/
- **Vendor API docs:** https://developers.sympla.com.br/api-doc/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sympla/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event By ID](actions/get-event-by-id.md) | read | Retrieves an event from Sympla by event ID. |
| [List Events](actions/list-events.md) | read | Retrieves the organizer's events from Sympla. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order By ID](actions/get-order-by-id.md) | read | Retrieves an order from Sympla by order ID. |
| [List Orders By Event](actions/list-orders-by-event.md) | read | Retrieves orders from Sympla for a specific event. |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Check In Participant](actions/check-in-participant.md) | update | Checks in a participant in Sympla by participant ID. |
| [List Participants By Event](actions/list-participants-by-event.md) | read | Retrieves participants from Sympla for a specific event. |
| [List Participants By Order](actions/list-participants-by-order.md) | read | Retrieves participants from Sympla for a specific order. |

