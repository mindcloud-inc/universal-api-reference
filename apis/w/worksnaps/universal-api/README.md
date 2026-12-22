# <img src="https://images.mindcloud.co/apps/icons/worksnaps-icon_1776344305513.png" alt="Worksnaps logo" width="28" height="28"> Worksnaps: Universal API

Worksnaps is a time tracking and employee monitoring platform for remote teams. This app wraps the official Worksnaps XML REST API for projects, tasks, time entries, assignments, users, and reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/worksnaps/latest
- **Category:** Productivity / Project Management
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.worksnaps.com
- **Vendor API docs:** https://api.worksnaps.com/api_docs/api_overview.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worksnaps/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new project](actions/create-a-new-project.md) | create | Creates a new project in Worksnaps. |
| [Delete a project](actions/delete-a-project.md) | delete | Deletes an existing project from Worksnaps. |
| [Get a specific project](actions/get-a-specific-project.md) | read | Retrieves a specific project from Worksnaps. |
| [Get list of projects](actions/get-projects.md) | read | Retrieves projects for the current user from Worksnaps. |
| [Update an existing project](actions/update-an-existing-project.md) | update | Updates an existing project in Worksnaps. |

### Project Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get time entry or time summary report](actions/get-time-entry-or-time-summary-report.md) | read | Retrieves a project time report from Worksnaps. |

### Summary Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get the time report of the projects and users you manage](actions/get-the-time-report-of-the-projects-and-users-you-manage.md) | read | Retrieves managed project time reports from Worksnaps. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Task](actions/create-a-task.md) | create | Creates a new task in a Worksnaps project. |
| [Deletes a task](actions/deletes-a-task.md) | delete | Deletes an existing task from a Worksnaps project. |
| [Get a Task](actions/get-a-task.md) | read | Retrieves a task from a Worksnaps project. |
| [Get Tasks In a Project](actions/get-tasks-in-a-project.md) | read | Retrieves tasks in a specific Worksnaps project. |
| [Update a Task](actions/update-a-task.md) | update | Updates an existing task in a Worksnaps project. |

### Task Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create a task assignment (i.e., assign a user to a task)](actions/create-a-task-assignment-ie-assign-a-user-to-a-task.md) | create | Creates a task assignment in a Worksnaps project. |
| [Delete a task assignment](actions/delete-a-task-assignment.md) | delete | Deletes an existing task assignment from Worksnaps. |
| [Delete a Task Assignment by ID](actions/delete-a-task-assignment-by-id.md) | delete | Deletes an existing task assignment from Worksnaps. |
| [Get a task assignment](actions/get-a-task-assignment.md) | read | Retrieves a task assignment from a Worksnaps project. |
| [Get tasks assignments](actions/get-tasks-assignments.md) | read | Retrieves task assignments from a Worksnaps project. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Creating offline time entries for a user](actions/creating-offline-time-entries-for-a-user.md) | create | Creates offline time entries for a user in Worksnaps. |
| [Delete time entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Worksnaps. |
| [For creating offline time entries for YOURSELF](actions/for-creating-offline-time-entries-for-yourself.md) | create | Creates offline time entries for yourself in Worksnaps. |
| [Get a time entry](actions/get-a-time-entry.md) | read | Retrieves a time entry from a Worksnaps project. |
| [Get full resolution screenshot URL](actions/get-full-resolution-screenshot-url.md) | read | Retrieves a full-resolution screenshot URL from Worksnaps. |
| [Get time entries for a user in a project](actions/get-time-entries-for-a-user-in-a-project.md) | read | Retrieves a user's time entries from a Worksnaps project. |
| [Get time entries in a project (for one or more users)](actions/get-time-entries-in-a-project-for-one-or-more-users.md) | read | Retrieves time entries from a Worksnaps project. |
| [Update time entry](actions/update-time-entry.md) | update | Updates an existing time entry in Worksnaps. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new user](actions/create-a-new-user.md) | create | Creates a new user in Worksnaps. |
| [Get a user](actions/get-a-user.md) | read | Retrieves a user from Worksnaps. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Worksnaps. |
| [Get list of users](actions/get-list-of-users.md) | read | Retrieves users from Worksnaps. |
| [Update a user](actions/update-a-user.md) | update | Updates an existing user in Worksnaps. |

### User Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create a user assignment (i.e., assign a user to a project)](actions/create-a-user-assignment-ie-assign-a-user-to-a-project.md) | create | Creates a user assignment in a Worksnaps project. |
| [Delete a user assignment](actions/delete-a-user-assignment.md) | delete | Deletes an existing user assignment from Worksnaps. |
| [Get a user assignment](actions/get-a-user-assignment.md) | read | Retrieves a user assignment from a Worksnaps project. |
| [Get users (i.e., all user assignments) in a project](actions/get-users-ie-all-user-assignments-in-a-project.md) | read | Retrieves user assignments from a Worksnaps project. |
| [Update a user assignment](actions/update-a-user-assignment.md) | update | Updates an existing user assignment in Worksnaps. |

