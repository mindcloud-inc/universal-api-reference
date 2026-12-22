# <img src="https://images.mindcloud.co/apps/icons/pm-logo-email_1775827098429.png" alt="ProjectManager logo" width="28" height="28"> ProjectManager: Universal API

Production-ready ProjectManager wrapper built from official REST API documentation with API key authentication and a curated 40-action catalog for projects, tasks, tags, resources, meetings, notifications, and risks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/projectManager/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.projectmanager.com
- **Vendor API docs:** https://developer.projectmanager.com/getting-started/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Me](actions/retrieve-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Me](actions/retrieve-me.md) | read | Retrieves current user details from ProjectManager. |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting](actions/create-meeting.md) | create | Creates a new meeting in ProjectManager. |
| [Get Meeting](actions/get-meeting.md) | read | Retrieves a meeting from ProjectManager. |
| [Update Meeting](actions/update-meeting.md) | update | Updates an existing meeting in ProjectManager. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Notification Read](actions/mark-notification-read.md) | create | Marks a notification as read in ProjectManager. |
| [Retrieve Notifications](actions/retrieve-notifications.md) | read | Retrieves notifications from ProjectManager. |
| [Unread Notification Count](actions/unread-notification-count.md) | read | Retrieves unread notification count from ProjectManager. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in ProjectManager. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from ProjectManager. |
| [Query Projects](actions/query-projects.md) | read | Finds projects in ProjectManager. |
| [Restore Project](actions/restore-project.md) | update | Restores a deleted project in ProjectManager. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a project from ProjectManager. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in ProjectManager. |

### Project Priority

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Project Priorities](actions/retrieve-project-priorities.md) | read | Retrieves project priorities from ProjectManager. |

### Project Template

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Project Templates](actions/retrieve-project-templates.md) | read | Retrieves project templates from ProjectManager. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in ProjectManager. |
| [Query Resources](actions/query-resources.md) | read | Finds resources in ProjectManager. |
| [Retrieve Resource](actions/retrieve-resource.md) | read | Retrieves a resource from ProjectManager. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in ProjectManager. |

### Risk

| Action | Operation | Description |
| --- | --- | --- |
| [Get Risk](actions/get-risk.md) | read | Retrieves a risk from ProjectManager. |
| [Query Risks](actions/query-risks.md) | read | Finds risks in ProjectManager. |
| [Update Risk](actions/update-risk.md) | update | Updates an existing risk in ProjectManager. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in ProjectManager. |
| [Query Tags](actions/query-tags.md) | read | Finds tags in ProjectManager. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in ProjectManager. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in ProjectManager. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from ProjectManager. |
| [Fetch the first level child tasks from the task](actions/fetch-the-first-level-child-tasks-from-the-task.md) | read | Retrieves first-level subtasks from a task in ProjectManager. |
| [Query Tasks](actions/query-tasks.md) | read | Finds tasks in ProjectManager. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from ProjectManager. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in ProjectManager. |

### Task Assignee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update TaskAssignee](actions/create-or-update-task-assignee.md) | update | Creates or updates task assignees in ProjectManager. |
| [Returns task assignees](actions/returns-task-assignees.md) | read | Retrieves task assignees from ProjectManager. |

### Task Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Comment](actions/create-task-comment.md) | create | Creates a new task comment in ProjectManager. |
| [Retrieve Task Comments](actions/retrieve-task-comments.md) | read | Retrieves task comments from ProjectManager. |

### Task Priority

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Task Priorities](actions/retrieve-task-priorities.md) | read | Retrieves task priorities from ProjectManager. |

### Task Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add TaskTag to Task](actions/add-task-tag-to-task.md) | update | Adds a task tag to a task in ProjectManager. |
| [Remove TaskTag from Task](actions/remove-task-tag-from-task.md) | delete | Removes a task tag from a task in ProjectManager. |
| [Retrieve TaskTags](actions/retrieve-task-tags.md) | read | Retrieves task tags from ProjectManager. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Workspaces](actions/retrieve-workspaces.md) | read | Retrieves workspaces from ProjectManager. |

