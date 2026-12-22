# Queue Times: List Park Groups and Parks



```
POST https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/list-park-groups-and-parks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue Times `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/list-park-groups-and-parks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/list-park-groups-and-parks/run', {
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
      "": [
        {
          "id": 1,
          "name": "Ava Chen",
          "parks": [
            {
              "continent": "string",
              "country": "string",
              "id": 1,
              "latitude": "string",
              "longitude": "string",
              "name": "Ava Chen",
              "timezone": "string"
            }
          ]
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
| `[]` | array<object> |  |
| `[].id` | number |  |
| `[].name` | string |  |
| `[].parks` | array<object> |  |
| `[].parks[].continent` | string |  |
| `[].parks[].country` | string |  |
| `[].parks[].id` | number |  |
| `[].parks[].latitude` | string |  |
| `[].parks[].longitude` | string |  |
| `[].parks[].name` | string |  |
| `[].parks[].timezone` | string |  |

## Native endpoint

Through the native Queue Times API, this operation is `GET /parks.json` (base URL `https://queue-times.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-park-groups-and-parks.md) for the provider-specific parameters and requirements.

