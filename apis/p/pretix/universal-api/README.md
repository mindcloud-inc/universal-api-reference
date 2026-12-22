# <img src="https://images.mindcloud.co/apps/icons/pretix_1776783345760.png" alt="pretix logo" width="28" height="28"> pretix: Universal API

pretix is an open-source and hosted ticketing platform for selling tickets, managing events, orders, vouchers, check-in workflows, teams, and event operations through a documented REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pretix/latest
- **Category:** Support / Ticketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pretix.eu/
- **Vendor API docs:** https://docs.pretix.eu/dev/api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voucher](actions/get-voucher.md) | read | Retrieves a voucher from pretix. |
| [List Vouchers](actions/list-vouchers.md) | read | Retrieves vouchers from a pretix event. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from pretix. |
| [Get Event Settings](actions/get-event-settings.md) | read | Retrieves event settings from pretix. |
| [Get Sub Event](actions/get-sub-event.md) | read | Retrieves a sub-event from pretix. |
| [List Events](actions/list-events.md) | read | Retrieves events from a pretix organizer. |
| [List Sub Events](actions/list-sub-events.md) | read | Retrieves sub-events from a pretix event. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Invoice](actions/download-invoice.md) | read | Retrieves an invoice download from pretix. |
| [Download Order Ticket PDF](actions/download-order-ticket-pdf.md) | read | Retrieves an order ticket PDF from pretix. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quota](actions/get-quota.md) | read | Retrieves a quota from pretix. |
| [Get Quota Availability](actions/get-quota-availability.md) | read | Retrieves quota availability from pretix. |
| [List Quotas](actions/list-quotas.md) | read | Retrieves quotas from a pretix event. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from pretix. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from a pretix event. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Check In List](actions/get-check-in-list.md) | read | Retrieves a check-in list from pretix. |
| [List Check In Lists](actions/list-check-in-lists.md) | read | Retrieves check-in lists from a pretix event. |

### Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Position](actions/get-order-position.md) | read | Retrieves an order position from pretix. |
| [List Order Positions](actions/list-order-positions.md) | read | Retrieves order positions from a pretix event. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from pretix. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from a pretix event. |
| [Search Organizer Orders](actions/search-organizer-orders.md) | read | Searches orders across a pretix organizer. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organizer](actions/get-organizer.md) | read | Retrieves an organizer from pretix. |
| [Get Organizer Settings](actions/get-organizer-settings.md) | read | Retrieves organizer settings from pretix. |
| [List Organizers](actions/list-organizers.md) | read | Retrieves organizers from pretix. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Variation](actions/get-item-variation.md) | read | Retrieves an item variation from pretix. |
| [List Item Variations](actions/list-item-variations.md) | read | Retrieves item variations from pretix. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves an item from pretix. |
| [List Items](actions/list-items.md) | read | Retrieves items from a pretix event. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Search Check In Tickets](actions/search-check-in-tickets.md) | read | Searches check-in tickets in pretix. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves your pretix user profile. |

