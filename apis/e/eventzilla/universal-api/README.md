# <img src="https://images.mindcloud.co/apps/icons/eventzilla_1774376576981.png" alt="Eventzilla logo" width="28" height="28"> Eventzilla: Universal API

Manage events, attendees, orders, and check-ins

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eventzilla/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eventzilla.net
- **Vendor API docs:** https://developer.eventzilla.net/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (18)

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendee](actions/get-attendee.md) | read | Retrieves an attendee from Eventzilla. |
| [List Event Attendees](actions/list-event-attendees.md) | read | Retrieves attendees for an event from Eventzilla. |
| [Update Attendee Check-In](actions/update-attendee-check-in.md) | update | Updates attendee check-in status in Eventzilla. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Eventzilla. |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Checkout](actions/confirm-checkout.md) | update | Confirms a checkout in Eventzilla. |
| [Create Checkout](actions/create-checkout.md) | create | Creates a checkout in Eventzilla. |
| [Fill Checkout Order](actions/fill-checkout-order.md) | update | Updates checkout order details in Eventzilla. |
| [Prepare Checkout](actions/prepare-checkout.md) | read | Retrieves checkout details for an event date from Eventzilla. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Eventzilla. |
| [List Events](actions/list-events.md) | read | Retrieves events from Eventzilla. |
| [Toggle Event Sales](actions/toggle-event-sales.md) | update | Updates event sales status in Eventzilla. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Event Order](actions/cancel-event-order.md) | update | Cancels an event order in Eventzilla. |
| [Confirm Event Order](actions/confirm-event-order.md) | update | Confirms an event order in Eventzilla. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Tickets](actions/list-event-tickets.md) | read | Retrieves tickets for an event from Eventzilla. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Eventzilla by checkout ID or reference. |
| [List Event Transactions](actions/list-event-transactions.md) | read | Retrieves transactions for an event from Eventzilla. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Eventzilla. |
| [List Users](actions/list-users.md) | read | Retrieves users from Eventzilla. |

