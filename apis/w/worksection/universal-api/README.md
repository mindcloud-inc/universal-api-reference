# <img src="https://images.mindcloud.co/apps/icons/images-3_1775756578076.png" alt="Worksection logo" width="28" height="28"> Worksection: Universal API

Manage Worksection projects, tasks, comments, files, and time tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/worksection/latest
- **Category:** Productivity / Project Management
- **Actions:** 55
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://worksection.com
- **Vendor API docs:** https://worksection.com/en/faq/api-start.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worksection/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (55)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [List Comments](actions/list-comments.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Contact Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Group](actions/create-contact-group.md) | create |  |
| [List Contact Groups](actions/list-contact-groups.md) | read |  |

### Cost

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cost](actions/create-cost.md) | create |  |
| [Delete Cost](actions/delete-cost.md) | delete |  |
| [Get Costs Total](actions/get-costs-total.md) | read |  |
| [List Costs](actions/list-costs.md) | read |  |
| [Update Cost](actions/update-cost.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read |  |
| [List Files](actions/list-files.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Project](actions/activate-project.md) | update |  |
| [Close Project](actions/close-project.md) | update |  |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Project Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Events](actions/list-project-events.md) | read |  |

### Project Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Group](actions/create-project-group.md) | create |  |
| [List Project Groups](actions/list-project-groups.md) | read |  |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Members](actions/add-project-members.md) | create |  |
| [Remove Project Members](actions/remove-project-members.md) | delete |  |

### Project Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Tag](actions/create-project-tag.md) | create |  |
| [List Project Tags](actions/list-project-tags.md) | read |  |
| [Update Project Tag](actions/update-project-tag.md) | update |  |

### Project Tag Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Tag Group](actions/create-project-tag-group.md) | create |  |
| [List Project Tag Groups](actions/list-project-tag-groups.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe](actions/subscribe.md) | create |  |
| [Unsubscribe](actions/unsubscribe.md) | delete |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Task](actions/complete-task.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List All Tasks](actions/list-all-tasks.md) | read |  |
| [List Project Tasks](actions/list-project-tasks.md) | read |  |
| [Reopen Task](actions/reopen-task.md) | update |  |
| [Search Tasks](actions/search-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### Task Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Tag](actions/create-task-tag.md) | create |  |
| [List Task Tags](actions/list-task-tags.md) | read |  |
| [Update Task Tag](actions/update-task-tag.md) | update |  |

### Task Tag Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Tag Group](actions/create-task-tag-group.md) | create |  |
| [List Task Tag Groups](actions/list-task-tag-groups.md) | read |  |

### Timer

| Action | Operation | Description |
| --- | --- | --- |
| [List Timers](actions/list-timers.md) | read |  |
| [Stop Timer](actions/stop-timer.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [List Users](actions/list-users.md) | read |  |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Group](actions/create-user-group.md) | create |  |
| [List User Groups](actions/list-user-groups.md) | read |  |

### User Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Schedules](actions/get-user-schedules.md) | read |  |
| [Update User Schedule](actions/update-user-schedule.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

