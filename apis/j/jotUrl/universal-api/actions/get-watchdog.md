# JotUrl: Get Watchdog

Retrieves a watchdog from JotUrl.

```
POST https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/get-watchdog/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JotUrl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/get-watchdog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/get-watchdog/run', {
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
      "spider": "string",
      "watchdog": "string",
      "watchdog_is_default": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `spider` | string |  |
| `watchdog` | string |  |
| `watchdog_is_default` | string |  |

## Native endpoint

Through the native JotUrl API, this operation is `GET /watchdogs/info` (base URL `https://joturl.com/a/i1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-watchdog.md) for the provider-specific parameters and requirements.

