# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-20-as-16_1776712753084.png" alt="Eventix logo" width="28" height="28"> Eventix: Universal API

Eventix is an event ticketing platform for managing events, shops, tickets, products, orders, coupons, and related reporting through the Weeztix API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eventix/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eventix.io
- **Vendor API docs:** https://docs.weeztix.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Events](actions/get-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "normal"
  }
}'
```

## Actions (40)

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific Coupon](actions/get-coupon-specific.md) | read | Retrieves a specific coupon from Eventix. |
| [Get Coupons](actions/get-coupons.md) | read | Retrieves coupons from Eventix. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific EventDate](actions/get-event-date-specific.md) | read | Retrieves a specific event date from Eventix. |
| [Retrieve the Event of an EventDate](actions/get-event-date-specific-event.md) | read | Retrieves the parent event of an Eventix event date. |
| [Retrieve the Location of an EventDate](actions/get-event-date-specific-location.md) | read | Retrieves the location of an Eventix event date. |
| [Get EventDates](actions/get-event-dates.md) | read | Retrieves event dates from Eventix. |
| [Get a specific Event](actions/get-event-specific.md) | read | Retrieves a specific event from Eventix. |
| [Get analysis of an Event](actions/get-event-specific-analysis.md) | read | Retrieves analysis for an Eventix event. |
| [Get EventDates for Event](actions/get-event-specific-event-dates.md) | read | Retrieves event dates for an Eventix event. |
| [Get EventDates for Event with Products](actions/get-event-specific-event-dates-with-products.md) | read | Retrieves event dates with products for an Eventix event. |
| [Get Location of Event](actions/get-event-specific-event-location.md) | read | Retrieves the location of an Eventix event. |
| [Get Scanning stats for an event](actions/get-event-specific-scanning-stats.md) | read | Retrieves scanning stats for an Eventix event. |
| [Get all Shops of an Event](actions/get-event-specific-shops.md) | read | Retrieves shops for an Eventix event. |
| [Get Ticket Types for Event](actions/get-event-tickets.md) | read | Retrieves ticket types for an Eventix event. |
| [Get Ticket Types for Event with Products](actions/get-event-tickets-with-products.md) | read | Retrieves ticket types with products for an Eventix event. |
| [Get Ticket Types for Event with Shops](actions/get-event-tickets-with-shops.md) | read | Retrieves ticket types with shops for an Eventix event. |
| [Get Events](actions/get-events.md) | read | Retrieves events from Eventix. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a specific Location](actions/get-event-location-specific.md) | read | Retrieves a specific location from Eventix. |
| [Get EventDates for specific Location](actions/get-event-location-specific-event-dates.md) | read | Retrieves event dates for an Eventix location. |
| [Get Locations](actions/get-event-locations.md) | read | Retrieves locations from Eventix. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get an entire specific Order](actions/get-order-specific.md) | read | Retrieves a specific order from Eventix. |
| [Get Order status link](actions/search-order-by-payment-id.md) | read | Finds an Eventix order status link by payment ID. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get specific Product Type](actions/get-product-specific.md) | read | Retrieves a specific product type from Eventix. |
| [Get attached EventDates of Product Type](actions/get-product-specific-event-dates.md) | read | Retrieves event dates for an Eventix product type. |
| [Get attached Metadata of Product Type](actions/get-product-specific-metadata.md) | read | Retrieves metadata for an Eventix product type. |
| [Get Ticket Types of Product Type](actions/get-product-specific-tickets.md) | read | Retrieves ticket types for an Eventix product type. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific Ticket Type](actions/get-ticket-specific.md) | read | Retrieves a specific ticket type from Eventix. |
| [Get attached EventDates of Ticket Type](actions/get-ticket-specific-event-dates.md) | read | Retrieves event dates for an Eventix ticket type. |
| [Get all ProductGroups for this Ticket Type](actions/get-ticket-specific-product-groups.md) | read | Retrieves product groups for an Eventix ticket type. |
| [Get all ProductGroups with Product Types for this Ticket Type](actions/get-ticket-specific-product-groups-with-products.md) | read | Retrieves product groups with products for an Eventix ticket type. |
| [Retrieve all Product Types attached to this Ticket Type](actions/get-ticket-specific-products.md) | read | Retrieves product types for an Eventix ticket type. |
| [Get all Shops this Ticket Type is attached to](actions/ticket-list-shops.md) | read | Retrieves shops for an Eventix ticket type. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific Shop](actions/get-shop-specific.md) | read | Retrieves a specific shop from Eventix. |
| [Get attached Metadata of Shop](actions/get-shop-specific-metadata.md) | read | Retrieves metadata for an Eventix shop. |
| [Get a specific Shop's options](actions/get-shop-specific-options.md) | read | Retrieves options for an Eventix shop. |
| [Get attached PaymentMethods of Shop](actions/get-shop-specific-payment-methods.md) | read | Retrieves payment methods for an Eventix shop. |
| [Get attached Products of Shop](actions/get-shop-specific-product.md) | read | Retrieves products for an Eventix shop. |
| [Get attached ShopTrackers of Shop](actions/get-shop-specific-shop-trackers.md) | read | Retrieves shop trackers for an Eventix shop. |
| [Get attached Ticket Types of Shop](actions/get-shop-specific-ticket.md) | read | Retrieves ticket types for an Eventix shop. |
| [Get Shops](actions/get-shops.md) | read | Retrieves shops from Eventix. |

