# <img src="https://images.mindcloud.co/apps/icons/images-16_1775852798963.png" alt="Formitize logo" width="28" height="28"> Formitize: Universal API

Connect to Formitize to work with tasks, forms, clients, contacts, and jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formitize/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://formitize.com
- **Vendor API docs:** https://mitechnologies.github.io/Formitize-NET-API/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formitize/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Add Client](actions/add-client.md) | create | Creates a new client in Formitize. |
| [Delete Client](actions/delete-client.md) | delete | Deactivates an existing client in Formitize. |
| [Edit Client](actions/edit-client.md) | update | Updates an existing client in Formitize. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Formitize. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Formitize. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in Formitize. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Formitize. |
| [Edit Contact](actions/edit-contact.md) | update | Updates an existing contact in Formitize. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Formitize. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Formitize. |

### Form Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Template](actions/get-form-template.md) | read | Retrieves a form template from Formitize. |
| [List Templates](actions/list-templates.md) | read | Retrieves form templates from Formitize. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Add Job](actions/add-job.md) | create | Creates a new job in Formitize. |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing job from Formitize. |
| [Edit Job](actions/edit-job.md) | update | Updates an existing job in Formitize. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Formitize. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from Formitize. |

### Job History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job History](actions/get-job-history.md) | read | Retrieves a job's history from Formitize. |

### Submitted Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submitted Form](actions/get-submitted-form.md) | read | Retrieves a submitted form from Formitize. |
| [List Submitted Forms](actions/list-submitted-forms.md) | read | Retrieves submitted forms from Formitize. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Formitize. |
| [Delete Task](actions/delete-task.md) | delete | Soft deletes an existing task in Formitize. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Formitize. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Formitize. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Formitize. |

