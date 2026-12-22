# PiAPI/Luma (unofficial): List PiAPI Luma Task History

Retrieves Luma task history from PiAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/list-piapi-luma-task-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Luma (unofficial) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/list-piapi-luma-task-history/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/list-piapi-luma-task-history/run', {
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
| `startTime` | number | no | Optional Unix timestamp lower bound for task-history results. |
| `endTime` | number | no | Optional Unix timestamp upper bound for task-history results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "data": [
          {}
        ],
        "page": 1,
        "size": 1,
        "total": 1
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data` | object |  |
| `data.data` | array<object> |  |
| `data.page` | number |  |
| `data.size` | number |  |
| `data.total` | number |  |
| `message` | string |  |

## Native endpoint

Through the native PiAPI/Luma (unofficial) API, this operation is `GET /api/open/tasks/histories` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-piapi-luma-task-history.md) for the provider-specific parameters and requirements.

