# Daytona: List Snapshots

Retrieves all snapshots from Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/list-snapshots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/list-snapshots/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/list-snapshots/run', {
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
| `name` | string | no | Filter by partial snapshot name match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cpu": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "disk": 1,
      "entrypoint": [
        "string"
      ],
      "errorReason": "string",
      "general": true,
      "gpu": 1,
      "id": "string",
      "imageName": "Ava Chen",
      "initialRunnerId": "string",
      "lastUsedAt": "2026-05-07T12:00:00.000Z",
      "mem": 1,
      "name": "Ava Chen",
      "organizationId": "string",
      "ref": "string",
      "regionIds": [
        "string"
      ],
      "size": 1,
      "state": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cpu` | number |  |
| `createdAt` | date |  |
| `disk` | number |  |
| `entrypoint` | array<string> |  |
| `errorReason` | string |  |
| `general` | boolean |  |
| `gpu` | number |  |
| `id` | string |  |
| `imageName` | string |  |
| `initialRunnerId` | string |  |
| `lastUsedAt` | date |  |
| `mem` | number |  |
| `name` | string |  |
| `organizationId` | string |  |
| `ref` | string |  |
| `regionIds` | array<string> |  |
| `size` | number |  |
| `state` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Daytona API, this operation is `GET /snapshots` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-snapshots.md) for the provider-specific parameters and requirements.

