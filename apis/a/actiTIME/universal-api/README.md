# <img src="https://images.mindcloud.co/apps/icons/acti-time_1774883844481.png" alt="actiTIME logo" width="28" height="28"> actiTIME: Universal API

Track time, manage projects, and oversee teams and leave

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/actiTIME/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.actitime.com/
- **Vendor API docs:** https://www.actitime.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Type of Work](actions/get-default-type-of-work.md) | read | Retrieves the default type of work from actiTIME. |
| [Get Type of Work](actions/get-type-of-work.md) | read | Retrieves a type of work from actiTIME. |
| [List Types of Work](actions/list-types-of-work.md) | read | Retrieves a list of types of work from actiTIME. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leave Type](actions/get-leave-type.md) | read | Retrieves a leave type from actiTIME. |
| [List Leave Types](actions/list-leave-types.md) | read | Retrieves a list of leave types from actiTIME. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Comments](actions/list-customer-comments.md) | read | Retrieves comments for a customer in actiTIME. |
| [List Project Comments](actions/list-project-comments.md) | read | Retrieves comments for a project in actiTIME. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves comments for a task in actiTIME. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a specific customer from actiTIME. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from actiTIME. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Department](actions/get-department.md) | read | Retrieves a specific department from actiTIME. |
| [List Departments](actions/list-departments.md) | read | Retrieves a list of departments from actiTIME. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a specific project from actiTIME. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from actiTIME. |

### Resource Allocations

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Work Assignments](actions/get-user-work-assignments.md) | read | Retrieves a user's work assignments from actiTIME. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Schedule](actions/get-user-schedule.md) | read | Retrieves a user's schedule from actiTIME. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Status](actions/get-workflow-status.md) | read | Retrieves a workflow status from actiTIME. |
| [List Workflow Statuses](actions/list-workflow-statuses.md) | read | Retrieves a list of workflow statuses from actiTIME. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves a specific task from actiTIME. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from actiTIME. |

### Time Off Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leave Time](actions/get-leave-time.md) | read | Retrieves leave time records from actiTIME by date range. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Track](actions/get-time-track.md) | read | Retrieves time track records from actiTIME by date range. |

### Timezone Settings

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zone Groups](actions/list-time-zone-groups.md) | read | Retrieves time zone groups from actiTIME. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from actiTIME. |
| [Get User](actions/get-user.md) | read | Retrieves a specific user from actiTIME. |
| [List Customer Assigned Users](actions/list-customer-assigned-users.md) | read | Retrieves users assigned to a customer in actiTIME. |
| [List Project Assigned Users](actions/list-project-assigned-users.md) | read | Retrieves users assigned to a project in actiTIME. |
| [List Task Assigned Users](actions/list-task-assigned-users.md) | read | Retrieves users assigned to a task in actiTIME. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from actiTIME. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings and Info](actions/get-settings-and-info.md) | read | Retrieves workspace settings and info from actiTIME. |

