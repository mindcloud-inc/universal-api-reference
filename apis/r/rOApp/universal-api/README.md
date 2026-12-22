# <img src="https://images.mindcloud.co/apps/icons/r-oapp_1774360648272.png" alt="RO App logo" width="28" height="28"> RO App: Universal API

RO App is a field-service and operations platform for managing contacts, bookings, estimates, orders, invoices, employees, and company data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rOApp/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://web.roapp.io
- **Vendor API docs:** https://roapp.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create |  |
| [Get Booking](actions/get-booking.md) | read |  |
| [List Bookings](actions/list-bookings.md) | read |  |
| [Update Booking](actions/update-booking.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read |  |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create |  |
| [Get Estimate](actions/get-estimate.md) | read |  |
| [List Estimates](actions/list-estimates.md) | read |  |
| [Update Estimate](actions/update-estimate.md) | update |  |

### Estimate Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate Item](actions/create-estimate-item.md) | create |  |
| [List Estimate Items](actions/list-estimate-items.md) | read |  |
| [Update Estimate Item](actions/update-estimate-item.md) | update |  |

### Estimate Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Estimate Statuses](actions/list-estimate-statuses.md) | read |  |
| [Update Estimate Status](actions/update-estimate-status.md) | update |  |

### Estimate Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Estimate Types](actions/list-estimate-types.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoice Items](actions/list-invoice-items.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Invoice Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Statuses](actions/list-invoice-statuses.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Update Order](actions/update-order.md) | update |  |

### Order Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Item](actions/create-order-item.md) | create |  |
| [List Order Items](actions/list-order-items.md) | read |  |
| [Update Order Item](actions/update-order-item.md) | update |  |

### Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Statuses](actions/list-order-statuses.md) | read |  |
| [Update Order Status](actions/update-order-status.md) | update |  |

### Order Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Types](actions/list-order-types.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |
| [Update Organization](actions/update-organization.md) | update |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Get Person](actions/get-person.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [Update Person](actions/update-person.md) | update |  |

### Tax

| Action | Operation | Description |
| --- | --- | --- |
| [List Taxes](actions/list-taxes.md) | read |  |

