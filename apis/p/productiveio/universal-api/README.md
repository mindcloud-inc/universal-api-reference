# <img src="https://images.mindcloud.co/apps/icons/productiveio_1773769127887.png" alt="Productive.io logo" width="28" height="28"> Productive.io: Universal API

Manage projects, people, time tracking, deals, budgets, and financial operations in Productive.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productiveio/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://productive.io/
- **Vendor API docs:** https://developer.productive.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from your Productive.io account. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from your Productive.io account. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from your Productive.io account. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from your Productive.io account. |

### Contact Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Entry](actions/get-contact-entry.md) | read | Retrieves a contact entry from your Productive.io account. |
| [List Contact Entries](actions/list-contact-entries.md) | read | Retrieves contact entries from your Productive.io account. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract](actions/get-contract.md) | read | Retrieves a contract from your Productive.io account. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from your Productive.io account. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from your Productive.io account. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from your Productive.io account. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expense](actions/get-expense.md) | read | Retrieves an expense from your Productive.io account. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from your Productive.io account. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from your Productive.io account. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from your Productive.io account. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from your Productive.io account. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your Productive.io account. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a person from your Productive.io account. |
| [List People](actions/list-people.md) | read | Retrieves people from your Productive.io account. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your Productive.io account. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Productive.io account. |

### Project Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Assignment](actions/get-project-assignment.md) | read | Retrieves a project assignment from your Productive.io account. |
| [List Project Assignments](actions/list-project-assignments.md) | read | Retrieves project assignments from your Productive.io account. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves a task from your Productive.io account. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Productive.io account. |

### Task List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task List](actions/get-task-list.md) | read | Retrieves a task list from your Productive.io account. |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists from your Productive.io account. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from your Productive.io account. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from your Productive.io account. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from your Productive.io account. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from your Productive.io account. |

### Timer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timer](actions/get-timer.md) | read | Retrieves a timer from your Productive.io account. |
| [List Timers](actions/list-timers.md) | read | Retrieves timers from your Productive.io account. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timesheet](actions/get-timesheet.md) | read | Retrieves a timesheet from your Productive.io account. |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from your Productive.io account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from your Productive.io account. |
| [List Users](actions/list-users.md) | read | Retrieves users from your Productive.io account. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from your Productive.io account. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from your Productive.io account. |

### Workflow Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Status](actions/get-workflow-status.md) | read | Retrieves a workflow status from your Productive.io account. |
| [List Workflow Statuses](actions/list-workflow-statuses.md) | read | Retrieves workflow statuses from your Productive.io account. |

