# TimeRex: List User Teams

Retrieves the current user's teams from TimeRex.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/list-user-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeRex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/list-user-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/list-user-teams/run', {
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
      "id": "string",
      "isPrimary": true,
      "name": "Ava Chen",
      "role": "string",
      "urlPath": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `isPrimary` | boolean |  |
| `name` | string |  |
| `role` | string |  |
| `urlPath` | string |  |

## Native endpoint

Through the native TimeRex API, this operation is `GET /user/me/teams` (base URL `https://timerex.net/api/beta`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-teams.md) for the provider-specific parameters and requirements.

