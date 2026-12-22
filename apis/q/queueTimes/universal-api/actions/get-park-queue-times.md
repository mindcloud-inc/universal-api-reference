# Queue Times: Get Park Queue Times



```
POST https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/get-park-queue-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue Times `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/get-park-queue-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/get-park-queue-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric park ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lands": [
        {
          "id": 1,
          "name": "Ava Chen",
          "rides": [
            {
              "id": 1,
              "is_open": true,
              "last_updated": "string",
              "name": "Ava Chen",
              "wait_time": 1
            }
          ]
        }
      ],
      "rides": [
        {
          "id": 1,
          "is_open": true,
          "last_updated": "string",
          "name": "Ava Chen",
          "wait_time": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lands` | array<object> |  |
| `lands[].id` | number |  |
| `lands[].name` | string |  |
| `lands[].rides` | array<object> |  |
| `lands[].rides[].id` | number |  |
| `lands[].rides[].is_open` | boolean |  |
| `lands[].rides[].last_updated` | string |  |
| `lands[].rides[].name` | string |  |
| `lands[].rides[].wait_time` | number |  |
| `rides` | array<object> |  |
| `rides[].id` | number |  |
| `rides[].is_open` | boolean |  |
| `rides[].last_updated` | string |  |
| `rides[].name` | string |  |
| `rides[].wait_time` | number |  |

## Native endpoint

Through the native Queue Times API, this operation is `GET /parks/:id/queue_times.json` (base URL `https://queue-times.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-park-queue-times.md) for the provider-specific parameters and requirements.

