# <img src="https://images.mindcloud.co/apps/icons/images_1776108197093.png" alt="Samedi logo" width="28" height="28"> Samedi: Universal API

Samedi Booking API wrapper for appointment availability, patient information, and booking workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/samedi/latest
- **Category:** Productivity / Scheduling
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.samedi.com/
- **Vendor API docs:** https://api-docs.samedi.de/booking-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Health Insurances](actions/list-health-insurances.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samedi/actions/list-health-insurances/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Appointment Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Book Appointment](actions/book-appointment.md) | create | Books an appointment in Samedi. |

### Appointment Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointment Categories](actions/list-appointment-categories.md) | read | Retrieves appointment categories from Samedi. |

### Appointment Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointment Types](actions/list-appointment-types.md) | read | Retrieves appointment types from Samedi. |

### Available Day

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Days](actions/list-available-days.md) | read | Retrieves available appointment days from Samedi. |

### Available Time

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Times](actions/list-available-times.md) | read | Retrieves available appointment times from Samedi. |

### Guest Appointment Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Guest Book Appointment](actions/guest-book-appointment.md) | create | Books an appointment in Samedi for a guest. |

### Guest Paid Appointment Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Guest Complete Paid Appointment](actions/guest-complete-paid-appointment.md) | create | Completes a paid appointment booking in Samedi for a guest. |

### Health Insurance

| Action | Operation | Description |
| --- | --- | --- |
| [List Health Insurances](actions/list-health-insurances.md) | read | Retrieves health insurances from Samedi. |

### Institution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Institution Details](actions/get-institution-details.md) | read | Retrieves institution details from Samedi. |

### Paid Appointment Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Paid Appointment](actions/complete-paid-appointment.md) | create | Completes a paid appointment booking in Samedi. |

### Patient Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [List Upcoming Patient Appointments](actions/list-upcoming-patient-appointments.md) | read | Retrieves upcoming patient appointments from Samedi. |

### Patient User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Patient User](actions/get-current-patient-user.md) | read | Retrieves the current patient user from Samedi. |

### Paypal Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create PayPal Order](actions/create-paypal-order.md) | create | Creates a PayPal order in Samedi. |

