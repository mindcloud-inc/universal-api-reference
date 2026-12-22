# Vacation Tracker: List Leave Types



```
POST https://connect.mindcloud.co/v2/universal/apps/vacationTracker/actions/list-leave-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vacation Tracker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vacationTracker/actions/list-leave-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vacationTracker/actions/list-leave-types/run', {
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
      "color": "string",
      "id": "string",
      "isActive": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string | Leave type color. |
| `id` | string | Leave type ID. |
| `isActive` | boolean | Whether this leave type is active. |
| `name` | string | Leave type name. |

## Native endpoint

Through the native Vacation Tracker API, this operation is `GET /leave-types` (base URL `https://api.vacationtracker.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leave-types.md) for the provider-specific parameters and requirements.

