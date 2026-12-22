# National Park Service: List Road Events

Retrieves road events from National Park Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-road-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a National Park Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-road-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-road-events/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parkCode` | string | no | NPS park code. |
| `type` | string | no | Road event type, such as incident or workzone. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        {}
      ],
      "road_event_feed_info": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `features` | array<object> |  |
| `road_event_feed_info` | object |  |
| `type` | string |  |

## Native endpoint

Through the native National Park Service API, this operation is `GET /roadevents` (base URL `https://developer.nps.gov/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-road-events.md) for the provider-specific parameters and requirements.

