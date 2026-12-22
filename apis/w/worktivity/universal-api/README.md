# <img src="https://images.mindcloud.co/apps/icons/worktivity-community_1778104264220.png" alt="Worktivity logo" width="28" height="28"> Worktivity: Universal API

Worktivity provides time tracking, employee monitoring, project/task management, productivity analytics, screenshots, payroll, and team operations APIs for organizations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/worktivity/latest
- **Category:** Human Resources / HRIS
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://useworktivity.com
- **Vendor API docs:** https://useworktivity.com/for-developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Application Usage Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Usage Summary](actions/get-application-usage-summary.md) | read | Retrieves application usage summaries from Worktivity. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Customer](actions/create-or-update-customer.md) | update | Creates or updates a customer in Worktivity. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Worktivity with optional filters. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Block or Unblock Employee](actions/block-or-unblock-employee.md) | update | Blocks or unblocks an employee in Worktivity. |
| [Create Employee](actions/create-employee.md) | create | Creates a new employee in Worktivity. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from Worktivity with optional filters. |
| [Update Employee](actions/update-employee.md) | update | Updates an existing employee in Worktivity. |

### Enumeration

| Action | Operation | Description |
| --- | --- | --- |
| [List System Enumerations](actions/list-system-enumerations.md) | read | Retrieves system enumeration values from Worktivity. |

### Productivity Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Productivity Insights](actions/get-productivity-insights.md) | read | Retrieves productivity insights from Worktivity for selected filters. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Project](actions/create-or-update-project.md) | update | Creates or updates a project in Worktivity. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Worktivity by project ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Worktivity with optional filters. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [List Screenshots](actions/list-screenshots.md) | read | Retrieves screenshots from Worktivity with optional filters. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Project Task](actions/create-or-update-project-task.md) | update | Creates or updates a project task in Worktivity. |
| [Get Project Task](actions/get-project-task.md) | read | Retrieves a project task from Worktivity by task ID. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves project tasks from Worktivity with optional filters. |
| [Update Project Task Assignees](actions/update-project-task-assignees.md) | update | Updates assignees for a project task in Worktivity. |
| [Update Project Task Status](actions/update-project-task-status.md) | update | Updates a project task status in Worktivity. |

### Task Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Task Comments](actions/list-project-task-comments.md) | read | Retrieves project task comments from Worktivity. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Team](actions/create-or-update-team.md) | update | Creates or updates a team in Worktivity. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Worktivity with optional filters. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Manual Time Entries](actions/list-manual-time-entries.md) | read | Retrieves manual time entries from Worktivity. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from Worktivity with date filters. |

### Work Times Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Work Times Analytics](actions/get-work-times-analytics.md) | read | Retrieves work time analytics from Worktivity. |

