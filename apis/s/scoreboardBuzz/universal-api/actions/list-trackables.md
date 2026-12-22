# Scoreboard Buzz: List Trackables

Retrieves trackables from Scoreboard Buzz.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-trackables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoreboard Buzz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-trackables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-trackables/run', {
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
      "id": 1,
      "trackable_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Scoreboard Buzz trackable ID. |
| `trackable_name` | string | Trackable display name. |

## Native endpoint

Through the native Scoreboard Buzz API, this operation is `GET /trackables` (base URL `https://api.scoreboardbuzz.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-trackables.md) for the provider-specific parameters and requirements.

