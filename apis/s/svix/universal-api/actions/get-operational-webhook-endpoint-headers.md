# Svix: Get Operational Webhook Endpoint Headers

Retrieves operational webhook endpoint headers from Svix.

```
POST https://connect.mindcloud.co/v2/universal/apps/svix/actions/get-operational-webhook-endpoint-headers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Svix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/svix/actions/get-operational-webhook-endpoint-headers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/svix/actions/get-operational-webhook-endpoint-headers/run', {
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
      "headers": {},
      "sensitive": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `headers` | object |  |
| `sensitive` | array<string> |  |

## Native endpoint

Through the native Svix API, this operation is `GET /api/v1/operational-webhook/endpoint/{endpoint_id}/headers` (base URL `https://api.us.svix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-operational-webhook-endpoint-headers.md) for the provider-specific parameters and requirements.

