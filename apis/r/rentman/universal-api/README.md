# <img src="https://images.mindcloud.co/apps/icons/rentman_1774468578623.png" alt="Rentman logo" width="28" height="28"> Rentman: Universal API

Manage projects, equipment, crew, and invoices in Rentman

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rentman/latest
- **Category:** Commerce / ERP
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rentman.io
- **Vendor API docs:** https://api.rentman.net

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create |  |
| [Get Appointment](actions/get-appointment.md) | read |  |
| [List Appointments](actions/list-appointments.md) | read |  |
| [Update Appointment](actions/update-appointment.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact Person

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Persons](actions/list-contact-persons.md) | read |  |

### Crew

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crew](actions/get-crew.md) | read |  |
| [List Crew](actions/list-crew.md) | read |  |

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Equipment](actions/get-equipment.md) | read |  |
| [List Equipment](actions/list-equipment.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Project Crew

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Crew](actions/list-project-crew.md) | read |  |

### Project Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Equipment](actions/list-project-equipment.md) | read |  |

### Project Function

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Function](actions/create-project-function.md) | create |  |
| [List Project Functions](actions/list-project-functions.md) | read |  |

### Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Crew Rates](actions/list-crew-rates.md) | read |  |

### Serial Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Equipment Serial Numbers](actions/list-equipment-serial-numbers.md) | read |  |

### Subproject

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Subprojects](actions/list-project-subprojects.md) | read |  |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [List Vehicles](actions/list-vehicles.md) | read |  |

