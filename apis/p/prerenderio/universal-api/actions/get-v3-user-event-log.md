# Prerender.io: List User Event Log

Retrieves the user event log from Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-user-event-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-user-event-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-user-event-log/run', {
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
      "modifiedAt": "string",
      "modifiedBy": "string",
      "values": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `modifiedAt` | string |  |
| `modifiedBy` | string |  |
| `values` | object |  |

## Native endpoint

Through the native Prerender.io API, this operation is `GET /v3/user-event-log` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-v3-user-event-log.md) for the provider-specific parameters and requirements.

