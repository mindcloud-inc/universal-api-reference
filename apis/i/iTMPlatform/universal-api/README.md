# <img src="https://images.mindcloud.co/apps/icons/i-tmplatform_1775153284377.png" alt="ITM Platform logo" width="28" height="28"> ITM Platform: Universal API

Project, program, and portfolio management software for planning, delivery, resources, risks, financials, and reporting in ITM Platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iTMPlatform/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.itmplatform.com
- **Vendor API docs:** https://developers.itmplatform.com/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authentication](actions/get-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/get-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read |  |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Issue](actions/get-project-issue.md) | read |  |
| [List Project Issues](actions/list-project-issues.md) | read |  |
| [List Risk Associated Issue List](actions/list-risk-associated-issue-list.md) | read |  |
| [List Risk Associated Issues](actions/list-risk-associated-issues.md) | read |  |
| [Search Issues](actions/search-issues.md) | read |  |
| [Search Project Issues](actions/search-project-issues.md) | read |  |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [List Programs](actions/list-programs.md) | read |  |
| [Search Programs](actions/search-programs.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Budget](actions/get-project-budget.md) | read |  |
| [List Project Change History](actions/list-project-change-history.md) | read |  |
| [List Project Progress Reports](actions/list-project-progress-reports.md) | read |  |
| [List Project Swimlanes](actions/list-project-swimlanes.md) | read |  |
| [List Project Team](actions/list-project-team.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Search Projects](actions/search-projects.md) | read |  |

### Risk

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Risk](actions/get-project-risk.md) | read |  |
| [List Issue Risks](actions/list-issue-risks.md) | read |  |
| [List Project Risks](actions/list-project-risks.md) | read |  |
| [Search Project Risks](actions/search-project-risks.md) | read |  |
| [Search Risks](actions/search-risks.md) | read |  |

### Risk Manager

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Risk Managers](actions/list-project-risk-managers.md) | read |  |

### Risk Occurrence Management

| Action | Operation | Description |
| --- | --- | --- |
| [Get Risk Occurrence Management](actions/get-risk-occurrence-management.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authentication](actions/get-authentication.md) | read |  |

### Sprints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Sprint](actions/get-project-sprint.md) | read |  |
| [List Allocated Tasks For Sprint](actions/list-allocated-tasks-for-sprint.md) | read |  |
| [Search Project Sprints](actions/search-project-sprints.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Gantt](actions/get-project-gantt.md) | read |  |
| [Get Task](actions/get-task.md) | read |  |
| [Get Task Effort by Professional Category](actions/get-task-effort-by-professional-category.md) | read |  |
| [Get Task Effort by Team Member](actions/get-task-effort-by-team-member.md) | read |  |
| [Get Task Progress Report](actions/get-task-progress-report.md) | read |  |
| [List Agile Task Statuses](actions/list-agile-task-statuses.md) | read |  |
| [List Task Dependencies](actions/list-task-dependencies.md) | read |  |
| [List Task Progress Reports](actions/list-task-progress-reports.md) | read |  |
| [List Task Team](actions/list-task-team.md) | read |  |
| [Search Project Tasks](actions/search-project-tasks.md) | read |  |
| [Search Tasks](actions/search-tasks.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

