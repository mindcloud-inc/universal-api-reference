# Moodo & Moodo AIR: Update Schedule Active State

Updates a schedule's active state in Moodo.

```
POST https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/update-schedule-active-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moodo & Moodo AIR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/update-schedule-active-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/update-schedule-active-state/run', {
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
      "accepted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accepted` | boolean |  |

## Native endpoint

Through the native Moodo & Moodo AIR API, this operation is `PATCH /schedules/:id` (base URL `https://rest.moodo.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-schedule-active-state.md) for the provider-specific parameters and requirements.

