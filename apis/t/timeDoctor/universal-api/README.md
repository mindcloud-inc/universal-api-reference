# <img src="https://images.mindcloud.co/apps/icons/time-doctor_1776292247666.png" alt="Time Doctor logo" width="28" height="28"> Time Doctor: Universal API

Time Doctor is a workforce analytics and time tracking platform for teams. This app wraps the Time Doctor API for company, user, project, folder, task, and work-tracking operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timeDoctor/latest
- **Category:** Human Resources / HRIS
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.timedoctor.com
- **Vendor API docs:** https://api2.timedoctor.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authorization](actions/get-authorization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [List User Tokens](actions/list-user-tokens.md) | read | Retrieves user tokens from Time Doctor. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unrated Categories Count](actions/get-unrated-categories-count.md) | read | Retrieves unrated category counts from Time Doctor. |
| [List User Categories](actions/get-user-categories.md) | read | Retrieves user categories from Time Doctor. |
| [List Categories](actions/list-categories.md) | read | Retrieves productivity categories from Time Doctor. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Time Doctor. |
| [Get Company Timezones](actions/get-company-timezones.md) | read | Retrieves company timezones from Time Doctor. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Time Doctor. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invitation Status](actions/get-invitation-status.md) | read | Retrieves invitation status from Time Doctor. |
| [Invite User](actions/invite-user.md) | create | Creates a new user invitation in Time Doctor. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Time Doctor. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Time Doctor. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Time Doctor. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Time Doctor. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Time Doctor. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leave Stats](actions/get-leave-stats.md) | read | Retrieves leave stats from Time Doctor. |
| [List Work Schedule Issues](actions/list-work-schedule-issues.md) | read | Retrieves work schedule issues from Time Doctor. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Schedules](actions/list-work-schedules.md) | read | Retrieves work schedules from Time Doctor. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Time Doctor. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Time Doctor. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Time Doctor. |
| [Delete Task](actions/delete-task.md) | delete | Archives or restores a task in Time Doctor. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Time Doctor. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Time Doctor. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Time Doctor. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authorization](actions/get-authorization.md) | read | Retrieves authorization details from Time Doctor. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Time Doctor. |
| [Get User Totals](actions/get-user-totals.md) | read | Retrieves user totals from Time Doctor. |
| [List Managed Users](actions/list-managed-users.md) | read | Retrieves managed users from Time Doctor. |
| [List Users](actions/list-users.md) | read | Retrieves users from Time Doctor. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Time Doctor. |

