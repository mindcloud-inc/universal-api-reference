# <img src="https://images.mindcloud.co/apps/icons/web-work-time-tracker_1774987462618.png" alt="WebWork Time Tracker logo" width="28" height="28"> WebWork Time Tracker: Universal API

Track time, manage tasks, and automate payroll

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webWorkTimeTracker/latest
- **Category:** Productivity / Project Management
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webwork-tracker.com
- **Vendor API docs:** https://api-docs.webwork-tracker.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates an expense in WebWork Time Tracker. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from WebWork Time Tracker. |

### Leave Balance

| Action | Operation | Description |
| --- | --- | --- |
| [List Leave Balances](actions/list-leave-balances.md) | read | Retrieves leave balances from WebWork Time Tracker. |

### Leave Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Leaves](actions/list-leaves.md) | read | Retrieves leaves from WebWork Time Tracker. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Member](actions/archive-member.md) | delete | Archives a member in WebWork Time Tracker. |
| [Archive Project](actions/archive-project.md) | delete | Archives a project in WebWork Time Tracker. |
| [Create Contract](actions/create-contract.md) | create | Creates a new contract in WebWork Time Tracker. |
| [Create Project](actions/create-project.md) | create | Creates a new project in WebWork Time Tracker. |
| [Create Task](actions/create-task.md) | create | Creates a new task in WebWork Time Tracker. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from WebWork Time Tracker. |
| [Get Contract](actions/get-contract.md) | read | Retrieves a contract from WebWork Time Tracker. |
| [Get Member](actions/get-member.md) | read | Retrieves a member from WebWork Time Tracker. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from WebWork Time Tracker. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from WebWork Time Tracker. |
| [Invite Member](actions/invite-member.md) | create | Invites a new member to WebWork Time Tracker. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves workspace contracts from WebWork Time Tracker. |
| [List Members](actions/list-members.md) | read | Retrieves workspace members from WebWork Time Tracker. |
| [List Projects](actions/list-projects.md) | read | Retrieves workspace projects from WebWork Time Tracker. |
| [List Task Assignees](actions/list-task-assignees.md) | read | Retrieves task assignees from WebWork Time Tracker. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves project tasks from WebWork Time Tracker. |
| [Update Contract](actions/update-contract.md) | update | Updates an existing contract in WebWork Time Tracker. |
| [Update Member](actions/update-member.md) | update | Updates an existing member in WebWork Time Tracker. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in WebWork Time Tracker. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in WebWork Time Tracker. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Task to User](actions/assign-task-to-user.md) | update | Assigns a task to a user in WebWork Time Tracker. |
| [Unassign Task from User](actions/unassign-task-from-user.md) | update | Unassigns a user from a task in WebWork Time Tracker. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from WebWork Time Tracker. |

### Time Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Request](actions/create-time-request.md) | create | Creates a time request in WebWork Time Tracker. |
| [List Time Requests](actions/list-time-requests.md) | read | Retrieves time requests from WebWork Time Tracker. |

### Time Request Approval

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Time Request](actions/approve-time-request.md) | update | Approves a time request in WebWork Time Tracker. |
| [Reject Time Request](actions/reject-time-request.md) | update | Rejects a time request in WebWork Time Tracker. |

### Time Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Start Time Tracking](actions/start-time-tracking.md) | create | Starts time tracking in WebWork Time Tracker. |
| [Stop Time Tracking](actions/stop-time-tracking.md) | update | Stops time tracking in WebWork Time Tracker. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from WebWork Time Tracker. |

### Tracked Hours Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracked Hours Report](actions/get-tracked-hours-report.md) | read | Retrieves tracked hours reports from WebWork Time Tracker. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from WebWork Time Tracker. |

