# <img src="https://images.mindcloud.co/apps/icons/understory_1773950245603.png" alt="Understory logo" width="28" height="28"> Understory: Universal API

Manage Understory bookings, experiences, events, orders, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/understory/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://understory.io
- **Vendor API docs:** https://developer.understory.io/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Understory. |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from Understory. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Understory. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Understory. |
| [List Events](actions/list-events.md) | read | Retrieves events from Understory. |

### Event Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Availability](actions/get-event-availability.md) | read | Retrieves event availability from Understory. |
| [List Event Availability](actions/list-event-availability.md) | read | Retrieves event availability for an experience in Understory. |

### Experience

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experience](actions/get-experience.md) | read | Retrieves an experience from Understory. |
| [List Experiences](actions/list-experiences.md) | read | Retrieves experiences from Understory. |

### Information Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Information Requests](actions/list-information-requests.md) | read | Retrieves information requests for an experience in Understory. |

### Marketing Consent

| Action | Operation | Description |
| --- | --- | --- |
| [List Marketing Consents](actions/list-marketing-consents.md) | read | Retrieves marketing consents from Understory. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Understory. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Understory. |

### Order Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Line Items](actions/list-order-line-items.md) | read | Retrieves order line items from Understory. |

### Order Refund

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Refunds](actions/list-order-refunds.md) | read | Retrieves order refunds from Understory. |

### Order Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Transactions](actions/list-order-transactions.md) | read | Retrieves order transactions from Understory. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Tickets](actions/list-booking-tickets.md) | read | Retrieves tickets for a booking in Understory. |

### Ticket Variant

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Variants](actions/list-ticket-variants.md) | read | Retrieves ticket variants for an experience in Understory. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Understory. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a new webhook subscription in Understory. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes an existing webhook subscription from Understory. |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read | Retrieves a webhook subscription from Understory. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from Understory. |
| [Update Webhook Subscription](actions/update-webhook-subscription.md) | update | Updates an existing webhook subscription in Understory. |

