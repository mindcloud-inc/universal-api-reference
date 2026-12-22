# <img src="https://images.mindcloud.co/apps/icons/p-pmexpress_1774983251540.png" alt="PPM Express logo" width="28" height="28"> PPM Express: Universal API

PPM Express is an online project portfolio management platform. This app wraps the documented PPM Express Public API for projects, ideas, challenges, tasks, key dates, resources, and related portfolio-management entities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pPMExpress/latest
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ppm.express
- **Vendor API docs:** https://help.ppm.express/public-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pPMExpress/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Administrative Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Administrative Categories](actions/list-administrative-categories.md) | read |  |

### Calendar Exception

| Action | Operation | Description |
| --- | --- | --- |
| [List Global Calendar Exceptions](actions/list-global-calendar-exceptions.md) | read |  |

### Challenge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Challenge](actions/get-challenge.md) | read |  |
| [List Challenges](actions/list-challenges.md) | read |  |

### Challenge Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Challenge Fields](actions/list-challenge-fields.md) | read |  |

### Deliverable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Deliverable](actions/get-project-deliverable.md) | read |  |
| [List Project Deliverables](actions/list-project-deliverables.md) | read |  |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Get Idea](actions/get-idea.md) | read |  |
| [List Ideas](actions/list-ideas.md) | read |  |

### Idea Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Idea Fields](actions/list-idea-fields.md) | read |  |

### Key Date

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Key Date](actions/get-project-key-date.md) | read |  |
| [List Project Key Dates](actions/list-project-key-dates.md) | read |  |

### Key Date Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Key Date Fields](actions/list-key-date-fields.md) | read |  |

### Portfolio

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portfolio](actions/get-portfolio.md) | read |  |
| [List Portfolios](actions/list-portfolios.md) | read |  |

### Portfolio Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Portfolio Fields](actions/list-portfolio-fields.md) | read |  |

### Program

| Action | Operation | Description |
| --- | --- | --- |
| [Get Program](actions/get-program.md) | read |  |
| [List Programs](actions/list-programs.md) | read |  |

### Program Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Program Fields](actions/list-program-fields.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Project Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Fields](actions/list-project-fields.md) | read |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read |  |
| [List Resources](actions/list-resources.md) | read |  |

### Resource Calendar Exception

| Action | Operation | Description |
| --- | --- | --- |
| [List Resource Calendar Exceptions](actions/list-resource-calendar-exceptions.md) | read |  |

### Resource Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Resource Fields](actions/list-resource-fields.md) | read |  |

### Resource Work Week Hours

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Work Week Hours](actions/get-resource-work-week-hours.md) | read |  |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings](actions/get-settings.md) | read |  |

### Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Process Stages](actions/list-project-process-stages.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Tasks](actions/list-project-tasks.md) | read |  |

### Task Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Fields](actions/list-task-fields.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Task](actions/get-project-task.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Work Week Hours

| Action | Operation | Description |
| --- | --- | --- |
| [Get Global Work Week Hours](actions/get-global-work-week-hours.md) | read |  |

