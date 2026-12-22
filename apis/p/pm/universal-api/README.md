# <img src="https://images.mindcloud.co/apps/icons/pm_1775059465002.png" alt="5pm logo" width="28" height="28"> 5pm: Universal API

5pm is a project management platform for projects, tasks, users, groups, activities, and file attachments through the 5pm API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pm/latest
- **Category:** Productivity / Project Management
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.5pmweb.com
- **Vendor API docs:** https://www.5pmweb.com/help/api_docs.php

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Statuses](actions/list-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pm/actions/list-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in 5pm. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from 5pm. |
| [Remove Activity](actions/remove-activity.md) | delete | Deletes an existing activity from 5pm. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in 5pm. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Files](actions/attach-files.md) | create | Uploads files to an activity in 5pm. |
| [Download File](actions/download-file.md) | read | Downloads an activity file from 5pm. |
| [List Files](actions/list-files.md) | read | Retrieves activity files from 5pm. |
| [Remove File](actions/remove-file.md) | delete | Deletes an activity file from 5pm. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new project group in 5pm. |
| [List All Groups](actions/list-all-groups.md) | read | Retrieves all project groups from 5pm. |
| [Update Group](actions/update-group.md) | update | Updates an existing project group in 5pm. |

### Priority

| Action | Operation | Description |
| --- | --- | --- |
| [List Priorities](actions/list-priorities.md) | read | Retrieves task priorities from 5pm. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in 5pm. |
| [Get Project By Id](actions/get-project-by-id.md) | read | Retrieves a project from 5pm by ID. |
| [List All Projects](actions/list-all-projects.md) | read | Retrieves all projects from 5pm. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from 5pm. |
| [Remove Project](actions/remove-project.md) | delete | Deletes an existing project from 5pm. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in 5pm. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Sign In](actions/sign-in.md) | read | Signs in to 5pm and returns a session ID. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves project statuses from 5pm. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in 5pm. |
| [Get Task By Id](actions/get-task-by-id.md) | read | Retrieves a task from 5pm by ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from 5pm. |
| [Remove Task](actions/remove-task.md) | delete | Deletes an existing task from 5pm. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in 5pm. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in 5pm. |
| [Get User By Email](actions/get-user-by-email.md) | read | Retrieves a user from 5pm by email address. |
| [Get User By Id](actions/get-user-by-id.md) | read | Retrieves a user from 5pm by ID. |
| [List All Users](actions/list-all-users.md) | read | Retrieves all users from 5pm. |
| [Remove User](actions/remove-user.md) | delete | Deletes an existing user from 5pm. |
| [Update User](actions/update-user.md) | update | Updates an existing user in 5pm. |

