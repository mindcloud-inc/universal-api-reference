# <img src="https://images.mindcloud.co/apps/icons/mendato_1774461620874.png" alt="Mendato logo" width="28" height="28"> Mendato: Universal API

Mendato is a field service and business operations platform for cleaning and facility-service teams, covering customers, employees, objects, orders, operations, tickets, estimates, invoices, and time records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mendato/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mendato.com/
- **Vendor API docs:** https://developers.mendato.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Operation](actions/get-operation.md) | read |  |
| [List Operations](actions/list-operations.md) | read |  |
| [List Unassigned Operations](actions/list-unassigned-operations.md) | read |  |

### Attendance Records

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Records](actions/list-time-records.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read |  |
| [Get Next Employee Personnel Number](actions/get-next-employee-personnel-number.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |

### Estimates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create |  |
| [Get Estimate](actions/get-estimate.md) | read |  |
| [List Estimates](actions/list-estimates.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Object](actions/get-object.md) | read |  |
| [List Objects](actions/list-objects.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read |  |

