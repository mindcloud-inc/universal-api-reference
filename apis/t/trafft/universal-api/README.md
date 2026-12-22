# <img src="https://images.mindcloud.co/apps/icons/trafft_1773850830952.png" alt="Trafft logo" width="28" height="28"> Trafft: Universal API

Manage Trafft bookings, customers, services, and staff

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trafft/latest
- **Category:** Productivity / Scheduling
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trafft.com/
- **Vendor API docs:** https://documenter.getpostman.com/view/1487056/2sAY4x9MRe

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trafft/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from Trafft. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Trafft. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Trafft. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Trafft. |
| [Get Customer by ID](actions/get-customer-by-id.md) | read | Retrieves a customer from Trafft by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Trafft. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Trafft. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from Trafft. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Trafft. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves services from Trafft. |

