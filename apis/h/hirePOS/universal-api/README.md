# <img src="https://images.mindcloud.co/apps/icons/hire-pos_1774459836857.png" alt="HirePOS logo" width="28" height="28"> HirePOS: Universal API

Manage hire rentals, bookings, invoices, and equipment availability

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hirePOS/latest
- **Category:** Commerce / ERP
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hirepos.com.au/
- **Vendor API docs:** https://docs.hirepos.com/en/categories/524033-hirepos-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate](actions/authenticate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Availability Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability](actions/get-availability.md) | read | Retrieves item availability from HirePOS for a date range. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read | Validates API credentials for a HirePOS account. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in HirePOS. |

### Dispatched Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Dispatched Today](actions/list-dispatched-today.md) | read | Retrieves items dispatched today from HirePOS. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Delivery Pickup Status](actions/get-delivery-pickup-status.md) | read | Retrieves delivery and pickup status for an invoice from HirePOS. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Items](actions/list-items.md) | read | Finds items in HirePOS by item search fields. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in HirePOS. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package](actions/get-package.md) | read | Finds a package in HirePOS by package code. |

### Returned Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Returned Today](actions/list-returned-today.md) | read | Retrieves items returned today from HirePOS. |

### Sales Stock Level

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Stock Levels](actions/list-sales-stock-levels.md) | read | Retrieves sales stock levels from HirePOS as a CSV feed. |

### Website Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Website Booking](actions/create-website-booking.md) | create | Creates a new website booking in HirePOS. |
| [Get Website Booking](actions/get-website-booking.md) | read | Retrieves a website booking from HirePOS by ID. |

### Website Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last Website Order](actions/get-last-website-order.md) | read | Retrieves a customer's last website order from HirePOS by email. |

