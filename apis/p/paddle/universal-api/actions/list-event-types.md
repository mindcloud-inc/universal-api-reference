# Paddle: List Event Types

Retrieves a list of event types from Paddle.

```
POST https://connect.mindcloud.co/v2/universal/apps/paddle/actions/list-event-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paddle/actions/list-event-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paddle/actions/list-event-types/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "available_versions": [
            1
          ],
          "description": "string",
          "group": "string",
          "name": "Ava Chen"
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
| `data` | array<object> |  |
| `data[].available_versions` | array<number> |  |
| `data[].description` | string |  |
| `data[].group` | string |  |
| `data[].name` | string |  |

## Native endpoint

Through the native Paddle API, this operation is `GET event-types` (base URL `https://api.paddle.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-types.md) for the provider-specific parameters and requirements.

