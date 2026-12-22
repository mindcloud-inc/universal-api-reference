# Bridgit Bench: Remove Project Task Role Allocation



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/remove-project-task-role-allocation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/remove-project-task-role-allocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "projectId": 1,
    "taskId": "string",
    "id": 1,
    "personId": 1,
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/remove-project-task-role-allocation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "projectId": 1,
      "taskId": "string",
      "id": 1,
      "personId": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | The Account ID |
| `projectId` | number | yes | The Project ID |
| `taskId` | string | yes | The task ID that the role belongs to |
| `id` | number | yes | The role ID |
| `personId` | number | yes |  |
| `startDate` | date | yes |  |
| `endDate` | date | yes |  |
| `roleStartDate` | date | no | Optional. When provided, updates the unfilled role's start date before creating the allocation. Must be set together with ResourcePlanning.Contracts.TaskAllocationRequest.RoleEndDate — supplying only one will fail validation. |
| `roleEndDate` | date | no | Optional. When provided, updates the unfilled role's end date before creating the allocation. Must be set together with ResourcePlanning.Contracts.TaskAllocationRequest.RoleStartDate — supplying only one will fail validation. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `DELETE /rp/api/v1/accounts/:accountId/projects/:projectId/tasks/:taskId/roles/:id/allocations` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-project-task-role-allocation.md) for the provider-specific parameters and requirements.

