# <img src="https://images.mindcloud.co/apps/icons/icone-new-150x150_1774981498571.png" alt="Leantime logo" width="28" height="28"> Leantime: Universal API

Manage strategy, plans, projects, tasks, and execution workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leantime/latest
- **Category:** Productivity / Project Management
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://leantime.io
- **Vendor API docs:** https://docs.leantime.io/api/README

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Project Types](actions/list-project-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-project-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (48)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Delete Client](actions/delete-client.md) | delete |  |
| [Get Client](actions/get-client.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create |  |
| [List Comments](actions/list-comments.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files By Module](actions/list-files-by-module.md) | read |  |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Milestone](actions/create-milestone.md) | create |  |
| [Get Milestone Progress](actions/get-milestone-progress.md) | read |  |
| [List Milestones](actions/list-milestones.md) | read |  |
| [Update Milestone](actions/update-milestone.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Check Clock Status](actions/check-clock-status.md) | read |  |
| [Delete File](actions/delete-file.md) | delete |  |
| [List Time Entries](actions/list-time-entries.md) | read |  |
| [Log Time](actions/log-time.md) | create |  |
| [Punch In](actions/punch-in.md) | create |  |
| [Punch Out](actions/punch-out.md) | update |  |
| [Upload File](actions/upload-file.md) | create |  |
| [Upsert Time Entry](actions/upsert-time-entry.md) | create |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Duplicate Project](actions/duplicate-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Progress](actions/get-project-progress.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Search Projects](actions/search-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Project Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Types](actions/list-project-types.md) | read |  |

### Sprint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sprint](actions/create-sprint.md) | create |  |
| [List Sprints](actions/list-sprints.md) | read |  |
| [Update Sprint](actions/update-sprint.md) | update |  |

### Status Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Status Labels](actions/list-status-labels.md) | read |  |

### Subtask

| Action | Operation | Description |
| --- | --- | --- |
| [List Subtasks](actions/list-subtasks.md) | read |  |
| [Upsert Subtask](actions/upsert-subtask.md) | update |  |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Delete Ticket](actions/delete-ticket.md) | delete |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read |  |
| [Move Ticket](actions/move-ticket.md) | update |  |
| [Search Tickets](actions/search-tickets.md) | read |  |
| [Update Ticket](actions/update-ticket.md) | update |  |

### Ticket Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Types](actions/list-ticket-types.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get User](actions/get-user.md) | read |  |
| [Get User by Email](actions/get-user-by-email.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

