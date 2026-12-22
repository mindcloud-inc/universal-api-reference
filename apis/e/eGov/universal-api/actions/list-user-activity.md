# e-Gov: List User Activity

Retrieves user activity from e-Gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGov/actions/list-user-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a e-Gov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGov/actions/list-user-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "35ba0c6e-0ae3-406e-b5f8-105c37bd5abf"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGov/actions/list-user-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "35ba0c6e-0ae3-406e-b5f8-105c37bd5abf"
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
| `id` | string | yes | Default: `35ba0c6e-0ae3-406e-b5f8-105c37bd5abf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activity_type": "string",
      "data": {},
      "id": "string",
      "object_id": "string",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activity_type` | string |  |
| `data` | object |  |
| `id` | string |  |
| `object_id` | string |  |
| `timestamp` | date |  |
| `user_id` | string |  |

## Native endpoint

Through the native e-Gov API, this operation is `GET /user_activity_list` (base URL `https://data.e-gov.go.jp/data/api/action`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-activity.md) for the provider-specific parameters and requirements.

