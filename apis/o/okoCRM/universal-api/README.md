# <img src="https://images.mindcloud.co/apps/icons/favicon-okocrm-com-48x48_1776947283635.png" alt="OkoCRM logo" width="28" height="28"> OkoCRM: Universal API

Connect OkoCRM to read and manage users, contacts, companies, deals, tasks, notes, pipelines, fields, and supporting CRM reference data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/okoCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://okocrm.com/
- **Vendor API docs:** https://okocrm.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/okoCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create company](actions/create-company.md) | create | Creates a new company in OkoCRM. |
| [Delete company](actions/delete-company.md) | delete | Deletes an existing company from OkoCRM. |
| [Get company](actions/get-company.md) | read | Retrieves company details from OkoCRM. |
| [Link company entities](actions/link-company-entities.md) | update | Links entities to a company in OkoCRM. |
| [List companies](actions/list-companies.md) | read | Retrieves companies from OkoCRM. |
| [Update company](actions/update-company.md) | update | Updates an existing company in OkoCRM. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create contact](actions/create-contact.md) | create | Creates a new contact in OkoCRM. |
| [Delete contact](actions/delete-contact.md) | delete | Deletes an existing contact from OkoCRM. |
| [Get contact](actions/get-contact.md) | read | Retrieves contact details from OkoCRM. |
| [Link contact entities](actions/link-contact-entities.md) | update | Links entities to a contact in OkoCRM. |
| [List contacts](actions/list-contacts.md) | read | Retrieves contacts from OkoCRM. |
| [Update contact](actions/update-contact.md) | update | Updates an existing contact in OkoCRM. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List fields](actions/list-fields.md) | read | Retrieves custom fields from OkoCRM. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create deal](actions/create-deal.md) | create | Creates a new deal in OkoCRM. |
| [Delete deal](actions/delete-deal.md) | delete | Deletes an existing deal from OkoCRM. |
| [Get deal](actions/get-deal.md) | read | Retrieves deal details from OkoCRM. |
| [Link deal entities](actions/link-deal-entities.md) | update | Links entities to a deal in OkoCRM. |
| [List deals](actions/list-deals.md) | read | Retrieves deals from OkoCRM. |
| [Update deal](actions/update-deal.md) | update | Updates an existing deal in OkoCRM. |

### Engagement Types

| Action | Operation | Description |
| --- | --- | --- |
| [List task types](actions/list-task-types.md) | read | Retrieves task types from OkoCRM. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List cities](actions/list-cities.md) | read | Retrieves cities from OkoCRM. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create note](actions/create-note.md) | create | Creates a new note in OkoCRM. |
| [List notes](actions/list-notes.md) | read | Retrieves notes from OkoCRM. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from OkoCRM. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [List pipeline stages](actions/list-pipeline-stages.md) | read | Retrieves pipeline stages for a pipeline in OkoCRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Complete task with comment](actions/complete-task-with-comment.md) | update | Marks a task as done in OkoCRM with a comment. |
| [Create task](actions/create-task.md) | create | Creates a new task in OkoCRM. |
| [Delete task](actions/delete-task.md) | delete | Deletes an existing task from OkoCRM. |
| [List tasks](actions/list-tasks.md) | read | Retrieves tasks from OkoCRM. |
| [Update task](actions/update-task.md) | update | Updates an existing task in OkoCRM. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List users](actions/list-users.md) | read | Retrieves users from OkoCRM. |

