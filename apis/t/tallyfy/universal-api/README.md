# <img src="https://images.mindcloud.co/apps/icons/tallyfy_1774277527141.png" alt="Tallyfy logo" width="28" height="28"> Tallyfy: Universal API

Tallyfy is an API-first workflow automation platform for managing templates, processes, tasks, guests, and related workflow operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tallyfy/latest
- **Category:** Productivity / Project Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tallyfy.com
- **Vendor API docs:** https://tallyfy.com/products/pro/integrations/open-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Member](actions/get-current-member.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tallyfy/actions/get-current-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [List Checklists](actions/list-checklists.md) | read | Retrieves checklist blueprints from your Tallyfy organization. |

### Checklists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Tallyfy. |
| [Create Template With Steps](actions/create-template-with-steps.md) | create | Creates a new template with steps in Tallyfy. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Tallyfy. |
| [List Templates](actions/list-templates.md) | read | Retrieves process templates from your Tallyfy organization. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Tallyfy. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from your Tallyfy organization. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks across your Tallyfy organization. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Process Task](actions/complete-process-task.md) | update | Completes a process task in Tallyfy. |
| [Create Task](actions/create-task.md) | create | Creates a new one-off task in Tallyfy. |
| [Get Process Task](actions/get-process-task.md) | read | Retrieves a process task from Tallyfy. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Tallyfy. |
| [List Process Tasks](actions/list-process-tasks.md) | read | Retrieves tasks for a process in Tallyfy. |
| [Reopen Process Task](actions/reopen-process-task.md) | update | Reopens a completed process task in Tallyfy. |
| [Search Tasks](actions/search-tasks.md) | read | Finds tasks in Tallyfy by search criteria. |
| [Update Process Task](actions/update-process-task.md) | update | Updates an existing process task in Tallyfy. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Tallyfy. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Member](actions/get-current-member.md) | read | Retrieves the current member from Tallyfy. |
| [List Users](actions/list-users.md) | read | Retrieves users from your Tallyfy organization. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guest](actions/create-guest.md) | create | Creates a new guest in Tallyfy. |
| [List Guests](actions/list-guests.md) | read | Retrieves guests from your Tallyfy organization. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Process](actions/create-process.md) | create | Creates a new process from a template in Tallyfy. |
| [Get Process](actions/get-process.md) | read | Retrieves a process from Tallyfy. |
| [List Processes](actions/list-processes.md) | read | Retrieves processes from your Tallyfy organization. |
| [Update Process](actions/update-process.md) | update | Updates an existing process in Tallyfy. |

