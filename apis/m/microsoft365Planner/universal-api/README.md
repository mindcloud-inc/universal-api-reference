# <img src="https://images.mindcloud.co/apps/icons/microsoft-planner-2024present_1776197312994.png" alt="Microsoft 365 Planner logo" width="28" height="28"> Microsoft 365 Planner: Universal API

Access Microsoft 365 Planner data through Microsoft Graph, including plans, buckets, tasks, and task details for work or school accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoft365Planner/latest
- **Category:** Productivity / Project Management
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://planner.cloud.microsoft
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/resources/planner-overview?view=graph-rest-1.0

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Microsoft 365 Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |

### Microsoft 365 Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read |  |

### Planner Bucket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bucket](actions/create-bucket.md) | create |  |
| [Get Bucket](actions/get-bucket.md) | read |  |

### Planner Buckets

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Buckets](actions/list-plan-buckets.md) | read |  |

### Planner Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create |  |
| [Get Plan](actions/get-plan.md) | read |  |

### Planner Plan Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan Details](actions/get-plan-details.md) | read |  |

### Planner Plans

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Plans](actions/list-group-plans.md) | read |  |
| [List My Plans](actions/list-my-plans.md) | read |  |

### Planner Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |

### Planner Task Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Details](actions/get-task-details.md) | read |  |

### Planner Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Plan Tasks](actions/list-plan-tasks.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

