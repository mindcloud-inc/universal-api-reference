# PiAPI/Kling: List Active Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/list-active-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Kling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/list-active-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/list-active-tasks/run', {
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
      "flux": {},
      "kling": {},
      "luma": {},
      "midjourney": {},
      "musicS": {},
      "musicU": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `flux` | object | Active task counts for Flux. |
| `kling` | object | Active task counts for Kling. |
| `luma` | object | Active task counts for Luma. |
| `midjourney` | object | Active task counts for Midjourney. |
| `musicS` | object | Active task counts for Music-S. |
| `musicU` | object | Active task counts for Music-U. |

## Native endpoint

Through the native PiAPI/Kling API, this operation is `GET /account/active_tasks` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-tasks.md) for the provider-specific parameters and requirements.

