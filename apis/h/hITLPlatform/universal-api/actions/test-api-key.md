# HITL Platform: Test API Key



```
POST https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/test-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HITL Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/test-api-key/run', {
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
      "account_status": "string",
      "api_key_id": "string",
      "email": "ava@example.com",
      "permissions": [
        [
          "string"
        ]
      ],
      "rate_limit": {
        "limit": 1,
        "remaining": 1,
        "reset_at": "2026-05-07T12:00:00.000Z"
      },
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_status` | string |  |
| `api_key_id` | string |  |
| `email` | string |  |
| `permissions[]` | array<string> |  |
| `rate_limit.limit` | number |  |
| `rate_limit.remaining` | number |  |
| `rate_limit.reset_at` | date |  |
| `user_id` | string |  |

## Native endpoint

Through the native HITL Platform API, this operation is `GET /test` (base URL `https://api.hitl.sh/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-api-key.md) for the provider-specific parameters and requirements.

