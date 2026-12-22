# <img src="https://images.mindcloud.co/apps/icons/datelist_1775039636351.png" alt="Datelist logo" width="28" height="28"> Datelist: Universal API

Datelist is an online scheduling platform API for calendars, products, booked slots, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/datelist/latest
- **Category:** Productivity / Scheduling
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://datelist.io
- **Vendor API docs:** https://apidoc.datelist.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calendars](actions/list-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datelist/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Booked Slot

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Booked Slot](actions/delete-booked-slot.md) | delete | Cancels an existing booked slot in Datelist. |
| [List Booked Slots](actions/list-booked-slots.md) | read | Retrieves booked slots from Datelist by email, calendar, or date. |
| [Update Booked Slot](actions/update-booked-slot.md) | update | Updates an existing booked slot in Datelist. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read | Retrieves available calendars from your Datelist account. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves available products from Datelist by name or calendar. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Datelist for booking notifications. |

