# IceCubes: List Action Items



```
POST https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/list-action-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IceCubes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/list-action-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/list-action-items/run', {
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
| `meetingId` | string | no | Filter action items by meeting ID. |
| `completed` | boolean | no | Filter by completion status. |
| `tag` | string | no | Filter by tag name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionItems": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionItems` | array<object> | List of action items. |
| `pagination` | object | Pagination metadata for the action item list. |

## Native endpoint

Through the native IceCubes API, this operation is `GET /action-items` (base URL `https://icecubes.app/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-action-items.md) for the provider-specific parameters and requirements.

