# <img src="https://images.mindcloud.co/apps/icons/t-metric_1774983035338.png" alt="TMetric logo" width="28" height="28"> TMetric: Universal API

Track time, manage tasks, manage clients, and report on project profitability.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tMetric/latest
- **Category:** Productivity / Project Management
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tmetric.com/
- **Vendor API docs:** https://app.tmetric.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Trackable Projects](actions/list-trackable-projects.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profitability Report](actions/get-profitability-report.md) | read |  |
| [Get Project Report](actions/get-project-report.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule](actions/get-schedule.md) | read |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Tracking Statuses](actions/list-time-tracking-statuses.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Tags](actions/list-project-tags.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Recent Tasks](actions/list-recent-tasks.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Patch Task](actions/patch-task.md) | update |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Managed Teams](actions/list-managed-teams.md) | read |  |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Add Time Entry Break](actions/add-time-entry-break.md) | create |  |
| [Create Time Entry](actions/create-time-entry.md) | create |  |
| [Delete Time Entry](actions/delete-time-entry.md) | delete |  |
| [Get Latest Time Entry](actions/get-latest-time-entry.md) | read |  |
| [List Recent Time Entries](actions/list-recent-time-entries.md) | read |  |
| [List Time Entries](actions/list-time-entries.md) | read |  |
| [Pin Recent Time Entry](actions/pin-recent-time-entry.md) | update |  |
| [Update Time Entry](actions/update-time-entry.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read |  |
| [Get Project Report Filters](actions/get-project-report-filters.md) | read |  |
| [List Task Changes](actions/list-task-changes.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Update Current User](actions/update-current-user.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Managers](actions/list-project-managers.md) | read |  |

