# Shipday: List Services

Retrieves all available services from Shipday.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-services/run', {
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
      "name": "Ava Chen",
      "prod": true,
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Third-party service provider name. |
| `prod` | boolean | Whether the service entry is production-enabled. |
| `status` | boolean | Whether the service is available. |

## Native endpoint

Through the native Shipday API, this operation is `GET /on-demand/services` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

