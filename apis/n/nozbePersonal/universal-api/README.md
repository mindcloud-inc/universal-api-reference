# <img src="https://images.mindcloud.co/apps/icons/skdlfj_1774637741947.png" alt="Nozbe Personal logo" width="28" height="28"> Nozbe Personal: Universal API

Manage tasks, projects, comments, and team collaboration

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nozbePersonal/latest
- **Category:** Productivity / Project Management
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nozbe.com
- **Vendor API docs:** https://api4.nozbe.com/v1/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nozbePersonal/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (35)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Attachment With Content](actions/upload-attachment-with-content.md) | create | Uploads file content to create a Nozbe Personal attachment. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Download Attachment Content](actions/download-attachment-content.md) | read | Retrieves attachment file content from Nozbe Personal. |
| [List Comment Attachments](actions/list-comment-attachments.md) | read | Retrieves attachments for a Nozbe Personal comment. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Nozbe Personal. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Nozbe Personal. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Nozbe Personal by ID. |
| [List Comments](actions/list-comments.md) | read | Retrieves accessible comments from Nozbe Personal. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Nozbe Personal. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Section](actions/delete-project-section.md) | delete | Deletes an existing project section from Nozbe Personal. |
| [Delete Reminder](actions/delete-reminder.md) | delete | Deletes an existing reminder from Nozbe Personal. |
| [Delete Tag Assignment](actions/delete-tag-assignment.md) | delete | Deletes an existing tag assignment from Nozbe Personal. |
| [List Project Sections](actions/list-project-sections.md) | read | Retrieves accessible project sections from Nozbe Personal. |
| [List Tags](actions/list-tags.md) | read | Retrieves accessible tags from Nozbe Personal. |
| [Update Project Section](actions/update-project-section.md) | update | Updates an existing project section in Nozbe Personal. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Nozbe Personal. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Nozbe Personal. |
| [Create Project From Template](actions/create-project-from-template.md) | create | Creates a new project from a Nozbe Personal template. |
| [List Projects](actions/list-projects.md) | read | Retrieves accessible projects from Nozbe Personal. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Nozbe Personal. |

### Project Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Section](actions/create-project-section.md) | create | Creates a new project section in Nozbe Personal. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Nozbe Personal. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Nozbe Personal by ID. |

### Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reminder](actions/create-reminder.md) | create | Creates a new reminder in Nozbe Personal. |
| [List Reminders](actions/list-reminders.md) | read | Retrieves accessible reminders from Nozbe Personal. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Nozbe Personal. |

### Tag Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag Assignment](actions/create-tag-assignment.md) | create | Creates a new tag assignment in Nozbe Personal. |
| [List Tag Assignments](actions/list-tag-assignments.md) | read | Retrieves accessible tag assignments from Nozbe Personal. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Nozbe Personal. |

### Task Recurrence

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Recurrences](actions/list-task-recurrences.md) | read | Retrieves accessible task recurrences from Nozbe Personal. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Nozbe Personal. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Nozbe Personal by ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves accessible tasks from Nozbe Personal. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Nozbe Personal. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Nozbe Personal by ID. |
| [List Teams](actions/list-teams.md) | read | Retrieves accessible teams from Nozbe Personal. |

