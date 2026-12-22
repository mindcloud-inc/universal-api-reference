# JoggAI: List Webhook Endpoints



```
POST https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-webhook-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JoggAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-webhook-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/list-webhook-endpoints/run', {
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
      "createdAt": 1,
      "endpointId": "string",
      "events": [
        [
          "string"
        ]
      ],
      "secret": "string",
      "status": "string",
      "url": "https://example.com",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Webhook creation timestamp |
| `endpointId` | string | Webhook endpoint identifier |
| `events[]` | array<string> | Subscribed webhook events |
| `secret` | string | Webhook signing secret |
| `status` | string | Endpoint status |
| `url` | string | Webhook destination URL |
| `username` | string | Webhook owner username |

## Native endpoint

Through the native JoggAI API, this operation is `GET /v2/endpoints` (base URL `https://api.jogg.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-endpoints.md) for the provider-specific parameters and requirements.

