# <img src="https://images.mindcloud.co/apps/icons/5ea1b3e904575bd504a5d6c119d5ab0f_1781293442024.png" alt="CheckFlow logo" width="28" height="28"> CheckFlow: Universal API

Create recurring checklists, workflows, and standard operating procedures

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/checkFlow/latest
- **Category:** Productivity / Project Management
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://checkflow.io
- **Vendor API docs:** https://docs.checkflow.io/docs/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Team Members](actions/list-team-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/list-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Analytics Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics](actions/get-analytics.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read |  |

### Assignee

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members And Groups](actions/list-team-members-and-groups.md) | read |  |

### Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checklist](actions/create-checklist.md) | create |  |
| [Create Checklist With Parameters](actions/create-checklist-with-parameters.md) | create |  |
| [Create Many Checklists](actions/create-many-checklists.md) | create |  |
| [Delete Checklist](actions/delete-checklist.md) | delete |  |
| [Delete Many Checklists](actions/delete-many-checklists.md) | delete |  |
| [Find Checklists](actions/find-checklists.md) | read |  |
| [Get Checklist Details](actions/get-checklist-details.md) | read |  |
| [Share Checklist](actions/share-checklist.md) | update |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Groups](actions/list-team-groups.md) | read |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Tag To Checklist Or Task](actions/assign-tag-to-checklist-or-task.md) | create |  |
| [Create Tag](actions/create-tag.md) | create |  |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Remove Tag Assignment](actions/remove-tag-assignment.md) | delete |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Assignees by Name](actions/add-task-assignees-by-name.md) | update |  |
| [Get Task Details](actions/get-task-details.md) | read |  |
| [List Tasks by Task Key](actions/list-tasks-by-task-key.md) | read |  |
| [Update Task Status](actions/update-task-status.md) | update |  |

### Task Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Task Assignments](actions/delete-task-assignments.md) | delete |  |
| [List Task Assignments](actions/list-task-assignments.md) | read |  |
| [Update Task Assignments](actions/update-task-assignments.md) | update |  |

### Task Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Comment](actions/create-task-comment.md) | create |  |

### Task Content

| Action | Operation | Description |
| --- | --- | --- |
| [Update Task Control Value](actions/update-task-control-value.md) | update |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### Template Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Template Tasks](actions/list-template-tasks.md) | read |  |

### Template Task Content

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Controls](actions/list-task-controls.md) | read |  |

### Uploaded File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Uploaded Checklist Files](actions/get-uploaded-checklist-files.md) | read |  |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create |  |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read |  |

