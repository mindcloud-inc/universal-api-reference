# <img src="https://images.mindcloud.co/apps/icons/bookafy_1774022405091.png" alt="Bookafy logo" width="28" height="28"> Bookafy: Universal API

Schedule appointments, manage customers, and coordinate staff availability

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bookafy/latest
- **Category:** Productivity / Scheduling
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bookafy.com/
- **Vendor API docs:** https://app.bookafy.com/api-docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Staff Users](actions/list-staff-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookafy/actions/list-staff-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Api Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from Bookafy. |

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates an appointment in Bookafy. |
| [Delete Appointment](actions/delete-appointment.md) | delete | Deletes or cancels an appointment in Bookafy. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from Bookafy by date range. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an appointment in Bookafy. |

### Appointment Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointment Types with Booking Links](actions/list-appointment-types-with-booking-links.md) | read | Retrieves appointment types and booking links from Bookafy. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Bookafy. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes a customer from Bookafy. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Bookafy. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Bookafy. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in Bookafy. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Staff Users](actions/list-staff-users.md) | read | Retrieves staff users from Bookafy. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Services with Details](actions/list-services-with-details.md) | read | Retrieves services with details from Bookafy. |

