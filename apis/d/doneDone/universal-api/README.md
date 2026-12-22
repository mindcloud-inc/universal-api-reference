# <img src="https://images.mindcloud.co/apps/icons/dd-logo-512x512-1-150x150_1774893040098.png" alt="DoneDone logo" width="28" height="28"> DoneDone: Universal API

Task management and shared inbox platform for teams to track work, manage projects, and collaborate on customer conversations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/doneDone/latest
- **Category:** Productivity / Project Management
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.donedone.com
- **Vendor API docs:** https://donedone.com/help-docs/public-api-webhooks/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from DoneDone. |

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task History](actions/get-task-history.md) | read | Retrieves task history from DoneDone. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Comment](actions/add-task-comment.md) | create | Creates a new task comment in DoneDone. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Priorities](actions/list-project-priorities.md) | read | Retrieves project priorities from DoneDone. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves project details from DoneDone. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from DoneDone. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Statuses](actions/list-project-statuses.md) | read | Retrieves project statuses from DoneDone. |
| [List Workflow Statuses](actions/list-workflow-statuses.md) | read | Retrieves workflow statuses from DoneDone. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Tags](actions/list-project-tags.md) | read | Retrieves project tags from DoneDone. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in DoneDone. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from DoneDone. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from DoneDone. |
| [Update Task Priority](actions/update-task-priority.md) | update | Updates an existing task priority in DoneDone. |
| [Update Task Status](actions/update-task-status.md) | update | Updates an existing task status in DoneDone. |
| [Update Task Title](actions/update-task-title.md) | update | Updates an existing task title in DoneDone. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves your DoneDone profile. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves workflow details from DoneDone. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from DoneDone. |

