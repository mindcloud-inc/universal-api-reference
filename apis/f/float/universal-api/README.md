# <img src="https://images.mindcloud.co/apps/icons/symbol_1773773995073.png" alt="Float logo" width="28" height="28"> Float: Universal API

Schedule teams, manage projects, and track time

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/float/latest
- **Category:** Productivity / Scheduling
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.float.com
- **Vendor API docs:** https://developer.float.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/float/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Float. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Float. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Milestone](actions/create-milestone.md) | create | Creates a new milestone in Float. |
| [List Milestones](actions/list-milestones.md) | read | Retrieves milestones from Float. |

### People Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get People Report](actions/get-people-report.md) | read | Retrieves a people report from Float. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Float. |
| [Get Person](actions/get-person.md) | read | Retrieves person details from Float. |
| [List People](actions/list-people.md) | read | Retrieves people from Float. |

### Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phase](actions/create-phase.md) | create | Creates a new phase in Float. |
| [List Phases](actions/list-phases.md) | read | Retrieves phases from Float. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Float. |
| [Get Project](actions/get-project.md) | read | Retrieves project details from Float. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Float. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Float. |

### Project Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Task](actions/create-project-task.md) | create | Creates a new project task in Float. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves project tasks from Float. |

### Projects Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Projects Report](actions/get-projects-report.md) | read | Retrieves a projects report from Float. |

### Resource Allocations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Allocation](actions/create-allocation.md) | create | Creates a new allocation in Float. |
| [Get Allocation](actions/get-allocation.md) | read | Retrieves allocation details from Float. |
| [List Allocations](actions/list-allocations.md) | read | Retrieves allocations from Float. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Float. |

### Time Off Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Off](actions/create-time-off.md) | create | Creates a new time off entry in Float. |
| [List Time Off](actions/list-time-off.md) | read | Retrieves time off entries from Float. |

### Time Off Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Off Types](actions/list-time-off-types.md) | read | Retrieves time off types from Float. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Logged Time](actions/create-logged-time.md) | create | Creates a new logged time entry in Float. |
| [List Logged Time](actions/list-logged-time.md) | read | Retrieves logged time entries from Float. |
| [Update Logged Time](actions/update-logged-time.md) | update | Updates an existing logged time entry in Float. |

