# SendApp: Health Check



```
POST https://connect.mindcloud.co/v2/universal/apps/sendApp/actions/health-check/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendApp/actions/health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendApp/actions/health-check/run', {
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
      "endpoints": {},
      "note": "string",
      "service": "string",
      "status": "string",
      "timestamp": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endpoints` | object | Documented endpoint summary returned by the health check. |
| `note` | string | Provider note about the API surface. |
| `service` | string | API service name. |
| `status` | string | Operational status. |
| `timestamp` | string | Server timestamp. |
| `version` | string | API version. |

## Native endpoint

Through the native SendApp API, this operation is `GET /health` (base URL `https://official.sendapp.cloud/apiv3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/health-check.md) for the provider-specific parameters and requirements.

