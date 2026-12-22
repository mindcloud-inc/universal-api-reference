# DevCycle: List Environments

Retrieves environments from DevCycle.

```
POST https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-environments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DevCycle `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "mindcloud"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-environments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "mindcloud"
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
| `project` | string | yes | Project key or ID. Default: `mindcloud`. |
| `page` | number | no | Page number starting at 1. Default: `1`. |
| `perPage` | number | no | Maximum items to return, up to 1000. Default: `100`. |
| `sortBy` | string | no | Field to sort by. One of: `0`, `1`, `2`, `3`, `4`. |
| `sortOrder` | string | no | Sort direction. One of: `0`, `1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search term with minimum length 3. |
| `createdBy` | string | no | Filter by creator user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "createdAt": "string",
      "createdBy": "string",
      "id": "string",
      "key": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "readonly": true,
      "sdkKeys": {
        "client": [
          [
            {}
          ]
        ],
        "mobile": [
          [
            {}
          ]
        ],
        "server": [
          [
            {}
          ]
        ]
      },
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `createdAt` | string |  |
| `createdBy` | string |  |
| `id` | string |  |
| `key` | string |  |
| `name` | string |  |
| `projectId` | string |  |
| `readonly` | boolean |  |
| `sdkKeys.client[]` | array<object> |  |
| `sdkKeys.mobile[]` | array<object> |  |
| `sdkKeys.server[]` | array<object> |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native DevCycle API, this operation is `GET /v1/projects/:project/environments` (base URL `https://api.devcycle.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-environments.md) for the provider-specific parameters and requirements.

