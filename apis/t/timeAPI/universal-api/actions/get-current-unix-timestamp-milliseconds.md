# TimeAPI: Get Current Unix Timestamp Milliseconds

Retrieves the current Unix timestamp in milliseconds from TimeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-current-unix-timestamp-milliseconds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-current-unix-timestamp-milliseconds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-current-unix-timestamp-milliseconds/run', {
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
      "unix_timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `unix_timestamp` | number | Current Unix timestamp in milliseconds. |

## Native endpoint

Through the native TimeAPI API, this operation is `GET /api/v1/time/current/unix_ms` (base URL `https://www.timeapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-unix-timestamp-milliseconds.md) for the provider-specific parameters and requirements.

