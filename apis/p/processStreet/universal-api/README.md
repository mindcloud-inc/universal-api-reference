# <img src="https://images.mindcloud.co/apps/icons/process-street_1773413967590.png" alt="Process Street logo" width="28" height="28"> Process Street: Universal API

Manage workflows, workflow runs, tasks, and data sets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/processStreet/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.process.st/
- **Vendor API docs:** https://public-api.process.st/api/v1.1/docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authentication](actions/test-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/test-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Approval

| Action | Operation | Description |
| --- | --- | --- |
| [Approve or Reject Task](actions/approve-or-reject-task.md) | update |  |
| [List Approvals](actions/list-approvals.md) | read |  |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authentication](actions/test-authentication.md) | read |  |

### Data Set

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Sets](actions/list-data-sets.md) | read |  |

### Data Set Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Set Record](actions/get-data-set-record.md) | read |  |
| [List Data Set Records](actions/list-data-set-records.md) | read |  |

### Form Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Fields](actions/list-form-fields.md) | read |  |

### Form Field Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Field Options](actions/list-form-field-options.md) | read |  |

### Form Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Form Field Values](actions/batch-update-form-field-values.md) | update |  |
| [List Task Form Field Values](actions/list-task-form-field-values.md) | read |  |
| [List Workflow Run Form Field Values](actions/list-workflow-run-form-field-values.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read |  |
| [List Workflow Run Tasks](actions/list-workflow-run-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read |  |

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Run](actions/create-workflow-run.md) | create |  |
| [Delete Workflow Run](actions/delete-workflow-run.md) | delete |  |
| [Get Workflow Run](actions/get-workflow-run.md) | read |  |
| [Search Workflow Runs](actions/search-workflow-runs.md) | read |  |
| [Update Workflow Run](actions/update-workflow-run.md) | update |  |

### Workflow Run Assignee

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Workflow Run User](actions/assign-workflow-run-user.md) | update |  |
| [List Workflow Run Assignees](actions/list-workflow-run-assignees.md) | read |  |
| [Unassign Workflow Run User](actions/unassign-workflow-run-user.md) | update |  |

