# <img src="https://images.mindcloud.co/apps/icons/images_1773251500651.png" alt="Ticket Tailor logo" width="28" height="28"> Ticket Tailor: Universal API

Sell tickets, manage events, and track orders with Ticket Tailor

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ticketTailor/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tickettailor.com/
- **Vendor API docs:** https://developers.tickettailor.com/docs/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Check In

| Action | Operation | Description |
| --- | --- | --- |
| [List Check Ins](actions/list-check-ins.md) | read | Retrieves box office check-ins from Ticket Tailor. |

### Checkout Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkout Forms](actions/list-checkout-forms.md) | read | Retrieves checkout forms from Ticket Tailor. |

### Checkout Form Element

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checkout Form Element](actions/get-checkout-form-element.md) | read | Retrieves a checkout form element from Ticket Tailor. |
| [List Checkout Form Elements](actions/list-checkout-form-elements.md) | read | Retrieves checkout form elements from Ticket Tailor. |

### Discount

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discount](actions/get-discount.md) | read | Retrieves a discount from Ticket Tailor. |
| [List Discounts](actions/list-discounts.md) | read | Retrieves discounts from Ticket Tailor. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Ticket Tailor. |
| [List Events](actions/list-events.md) | read | Retrieves box office events from Ticket Tailor. |

### Event Occurrence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Occurrence](actions/get-event-occurrence.md) | read | Retrieves an event occurrence from Ticket Tailor. |
| [List Event Occurrences](actions/list-event-occurrences.md) | read | Retrieves event occurrences for a Ticket Tailor event series. |

### Event Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Series](actions/get-event-series.md) | read | Retrieves an event series from Ticket Tailor. |
| [List Event Series](actions/list-event-series.md) | read | Retrieves box office event series from Ticket Tailor. |

### Hold

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hold](actions/get-hold.md) | read | Retrieves a hold from Ticket Tailor. |
| [List Holds](actions/list-holds.md) | read | Retrieves holds from Ticket Tailor. |

### Issued Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issued Ticket](actions/get-issued-ticket.md) | read | Retrieves an issued ticket from Ticket Tailor. |
| [List Issued Tickets](actions/list-issued-tickets.md) | read | Retrieves issued tickets from Ticket Tailor. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Ticket Tailor. |
| [List Orders](actions/list-orders.md) | read | Retrieves box office orders from Ticket Tailor. |

### Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Overview](actions/get-overview.md) | read | Retrieves box office overview statistics from Ticket Tailor. |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Checks if the Ticket Tailor API is responsive. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Ticket Tailor. |
| [List Products](actions/list-products.md) | read | Retrieves products from Ticket Tailor. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store](actions/get-store.md) | read | Retrieves store information from Ticket Tailor. |
| [List Stores](actions/list-stores.md) | read | Retrieves stores from Ticket Tailor. |

