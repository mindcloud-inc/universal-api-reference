# <img src="https://images.mindcloud.co/apps/icons/time-live_1775224717176.png" alt="TimeLive logo" width="28" height="28"> TimeLive: Universal API

TimeLive is a time tracking and project management platform for employees, projects, tasks, timesheets, expenses, and billing workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timeLive/latest
- **Category:** Productivity / Project Management
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.livetecs.com/
- **Vendor API docs:** https://livetecs.com/timelive/integrations/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves all client records from TimeLive. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read | Retrieves active employee records from TimeLive. |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [List Expenses](actions/list-expenses.md) | read | Retrieves all expense records from TimeLive. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from TimeLive. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all task records from TimeLive. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Entries By Employee Id And Date Range](actions/list-time-entries-by-employee-id-and-date-range.md) | read | Retrieves time entries from TimeLive by employee and date range. |

