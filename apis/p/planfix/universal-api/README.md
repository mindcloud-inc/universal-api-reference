# <img src="https://images.mindcloud.co/apps/icons/images-17_1774635245179.png" alt="Planfix logo" width="28" height="28"> Planfix: Universal API

Manage Planfix tasks, projects, contacts, and employees

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/planfix/latest
- **Category:** Productivity / Project Management
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://planfix.com
- **Vendor API docs:** https://help.planfix.com/restapidocs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Comment](actions/add-task-comment.md) | create | Creates a new task comment in Planfix. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes a comment from Planfix. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Planfix. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves comments for a task in Planfix. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact or company in Planfix. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact or company from Planfix. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts and companies from Planfix. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact or company in Planfix. |

### Contact Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Filters](actions/list-contact-filters.md) | read | Retrieves contact filters from Planfix. |

### Contact Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Templates](actions/list-contact-templates.md) | read | Retrieves contact and company templates from Planfix. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from Planfix. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from Planfix. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Planfix. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Planfix. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Planfix. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Planfix. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Planfix. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Planfix. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Planfix. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Planfix. |

### Task Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Filters](actions/list-task-filters.md) | read | Retrieves task filters from Planfix. |

