# <img src="https://images.mindcloud.co/apps/icons/run-sensible-icon_1775574093427.png" alt="RunSensible logo" width="28" height="28"> RunSensible: Universal API

RunSensible is a legal practice management and CRM platform for leads, contacts, companies, opportunities, matters, tasks, appointments, tickets, quotes, invoices, notes, teams, dashboards, documents, and reports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/runSensible/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.runsensible.com/
- **Vendor API docs:** https://help.runsensible.com/integration/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSensible/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "c6aaa7ff-ff5e-45fe-bc53-973062b499c9"
  }
}'
```

## Actions (46)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create |  |
| [Delete Appointment](actions/delete-appointment.md) | delete |  |
| [Get Appointment](actions/get-appointment.md) | read |  |
| [List Appointments](actions/list-appointments.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Delete Company](actions/delete-company.md) | delete |  |
| [Get Company](actions/get-company.md) | read |  |
| [Get Company Dashboard](actions/get-company-dashboard.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Get Contact Dashboard](actions/get-contact-dashboard.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [Get Invoice Dashboard](actions/get-invoice-dashboard.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Lead](actions/convert-lead.md) | update |  |
| [Create Lead](actions/create-lead.md) | create |  |
| [Delete Lead](actions/delete-lead.md) | delete |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [Get Lead Dashboard](actions/get-lead-dashboard.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read |  |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [Get Opportunity Dashboard](actions/get-opportunity-dashboard.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Dashboard](actions/get-project-dashboard.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quote](actions/get-quote.md) | read |  |
| [Get Quote Dashboard](actions/get-quote-dashboard.md) | read |  |
| [List Quotes](actions/list-quotes.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Task](actions/complete-task.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Delete Ticket](actions/delete-ticket.md) | delete |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [Get Ticket Dashboard](actions/get-ticket-dashboard.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read |  |

