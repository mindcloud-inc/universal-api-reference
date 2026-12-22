# Bridgit Bench: Get Workforce Spend Hours Breakdown



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/get-workforce-spend-hours-breakdown/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/get-workforce-spend-hours-breakdown/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "projectId": 1,
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z",
    "period": "Annual",
    "bounded": true,
    "roleNameIds[]": [
      1
    ],
    "roleType": "All",
    "salariedRoleType": "All",
    "opsPreconFilter": "0"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/get-workforce-spend-hours-breakdown/run', {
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
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z",
      "period": "Annual",
      "bounded": true,
      "roleNameIds[]": [1],
      "roleType": "All",
      "salariedRoleType": "All",
      "opsPreconFilter": "0"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | The Account ID |
| `projectId` | number | yes | The project ID the workforce belongs to |
| `startDate` | date | yes |  |
| `endDate` | date | yes |  |
| `period` | list<string> | yes | One of: `Annual`, `Month`, `Quarter`, `Week`. |
| `bounded` | boolean | yes |  |
| `roleNameIds[]` | array<number> | yes | RoleNameIds to filter by. [] for all. [1, 2, 3] |
| `roleType` | list<string> | yes | RoleType to filter by. Salaried by default. Hourly is not supported. One of: `All`, `Hourly`, `Salaried`. |
| `salariedRoleType` | list<string> | yes | SalariedRoleType to filter by. All by default. One of: `All`, `Operations`, `Preconstruction`. |
| `opsPreconFilter` | list<number> | yes | ResourcePlanning.Contracts.BreakdownRequest.OpsPreconFilter to filter by. ResourcePlanning.Contracts.OpsPreconFilter.OperationsPrecon by default. One of: `0`, `1`, `2`, `3`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `POST /rp/api/v1/accounts/:accountId/projects/:projectId/workforce-spend-reports/hours-breakdown` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-workforce-spend-hours-breakdown.md) for the provider-specific parameters and requirements.

