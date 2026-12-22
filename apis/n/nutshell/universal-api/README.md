# <img src="https://images.mindcloud.co/apps/icons/nutshell_1773351505459.png" alt="Nutshell logo" width="28" height="28"> Nutshell: Universal API

CRM for managing leads, contacts, companies, tasks, activities, notes, and related sales workflows in Nutshell.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nutshell/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nutshell.com
- **Vendor API docs:** https://developers.nutshell.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Leads](actions/list-leads.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutshell/actions/list-leads/run" \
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

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Nutshell. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Nutshell. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Nutshell. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Nutshell. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Nutshell. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Nutshell. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Nutshell. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Nutshell. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Nutshell. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Nutshell. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Nutshell. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Nutshell. |
| [Reopen Lead](actions/reopen-lead.md) | update | Reopens a closed lead in Nutshell. |
| [Set Lead Pipeline](actions/set-lead-pipeline.md) | update | Updates a lead's pipeline in Nutshell. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Nutshell. |
| [Update Lead Status](actions/update-lead-status.md) | update | Updates a lead's status in Nutshell. |

### Lead Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Stages](actions/list-lead-stages.md) | read | Retrieves a lead's stages from Nutshell. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Nutshell. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Nutshell. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Nutshell. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Nutshell. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Nutshell. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Nutshell. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Nutshell. |

