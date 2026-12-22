# <img src="https://images.mindcloud.co/apps/icons/cliniko_1775854217630.png" alt="Cliniko logo" width="28" height="28"> Cliniko: Universal API

Manage patients, appointments, invoices, and treatment notes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cliniko/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cliniko.com/
- **Vendor API docs:** https://docs.api.cliniko.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Patients](actions/list-patients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cliniko/actions/list-patients/run" \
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

### Appointment Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Appointment Type](actions/get-appointment-type.md) | read | Retrieves an appointment type from your Cliniko account. |
| [List Appointment Types](actions/list-appointment-types.md) | read | Retrieves appointment types from your Cliniko account. |

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendee](actions/get-attendee.md) | read | Retrieves an attendee from your Cliniko account. |
| [List Attendees](actions/list-attendees.md) | read | Retrieves attendees from your Cliniko account. |

### Billable Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Billable Items](actions/list-billable-items.md) | read | Retrieves billable items from your Cliniko account. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business](actions/get-business.md) | read | Retrieves a business from your Cliniko account. |
| [List Businesses](actions/list-businesses.md) | read | Retrieves businesses from your Cliniko account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Cliniko account. |

### Group Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Appointment](actions/get-group-appointment.md) | read | Retrieves a group appointment from your Cliniko account. |
| [List Group Appointments](actions/list-group-appointments.md) | read | Retrieves group appointments from your Cliniko account. |

### Individual Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Individual Appointment](actions/get-individual-appointment.md) | read | Retrieves an individual appointment from your Cliniko account. |
| [List Individual Appointments](actions/list-individual-appointments.md) | read | Retrieves individual appointments from your Cliniko account. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from your Cliniko account. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from your Cliniko account. |

### Invoice Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Items](actions/list-invoice-items.md) | read | Retrieves invoice items from your Cliniko account. |

### Medical Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Medical Alerts](actions/list-medical-alerts.md) | read | Retrieves medical alerts from your Cliniko account. |

### Patient

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient](actions/get-patient.md) | read | Retrieves a patient record from your Cliniko account. |
| [List Patients](actions/list-patients.md) | read | Retrieves patient records from your Cliniko account. |

### Patient Case

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Case](actions/get-patient-case.md) | read | Retrieves a patient case from your Cliniko account. |
| [List Patient Cases](actions/list-patient-cases.md) | read | Retrieves patient cases from your Cliniko account. |

### Practitioner

| Action | Operation | Description |
| --- | --- | --- |
| [Get Practitioner](actions/get-practitioner.md) | read | Retrieves a practitioner from your Cliniko account. |
| [List Practitioners](actions/list-practitioners.md) | read | Retrieves practitioners from your Cliniko account. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from your Cliniko account. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings](actions/get-settings.md) | read | Retrieves settings from your Cliniko account. |

