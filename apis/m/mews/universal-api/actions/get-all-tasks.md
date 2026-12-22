# Mews: Get All Tasks

Retrieves tasks from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `taskIds[]` | array<string> | no | Optional task identifiers to fetch specific tasks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "closedUtc": "2026-05-07T12:00:00.000Z",
      "createdUtc": "2026-05-07T12:00:00.000Z",
      "deadlineUtc": "2026-05-07T12:00:00.000Z",
      "departmentId": "string",
      "description": "string",
      "enterpriseId": "string",
      "id": "string",
      "name": "Ava Chen",
      "serviceOrderId": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closedUtc` | date | Closed timestamp in UTC when present. |
| `createdUtc` | date | Creation timestamp in UTC. |
| `deadlineUtc` | date | Deadline timestamp in UTC. |
| `departmentId` | string | Department identifier when present. |
| `description` | string | Task description when present. |
| `enterpriseId` | string | Enterprise identifier. |
| `id` | string | Unique identifier of the task. |
| `name` | string | Task name. |
| `serviceOrderId` | string | Service order identifier when present. |
| `state` | string | Current task state. |

## Native endpoint

Through the native Mews API, this operation is `POST /tasks/getAll` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-tasks.md) for the provider-specific parameters and requirements.

