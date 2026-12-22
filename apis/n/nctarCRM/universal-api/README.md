# <img src="https://images.mindcloud.co/apps/icons/favicon-nectar_1776269455952.png" alt="Néctar CRM logo" width="28" height="28"> Néctar CRM: Universal API

Manage contacts, opportunities, tasks, and CRM workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nctarCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nectarcrm.com.br
- **Vendor API docs:** https://nectarcrm.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nctarCRM/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (21)

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in Néctar CRM. |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves an appointment from Néctar CRM. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from Néctar CRM. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an existing appointment in Néctar CRM. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Néctar CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Néctar CRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Néctar CRM. |
| [Search Contacts by Email](actions/search-contacts-by-email.md) | read | Finds contacts in Néctar CRM by email address. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Néctar CRM. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from Néctar CRM. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Néctar CRM. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Néctar CRM. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from Néctar CRM. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Néctar CRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Néctar CRM. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Néctar CRM. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Néctar CRM. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Néctar CRM. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Origins](actions/list-origins.md) | read | Retrieves origins from Néctar CRM. |
| [List Qualifications](actions/list-qualifications.md) | read | Retrieves qualifications from Néctar CRM. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Néctar CRM. |

