# Blooio Messaging: Get Current Authentication Context

Retrieves the current authentication context from Blooio Messaging.

```
POST https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-current-authentication-context/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blooio Messaging `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-current-authentication-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-current-authentication-context/run', {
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
      "apiKey": "string",
      "authType": "string",
      "devices": [
        {}
      ],
      "integrationDetails": {},
      "metadata": {},
      "organization": {},
      "organizationId": "string",
      "usage": {},
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKey` | string |  |
| `authType` | string |  |
| `devices` | array<object> |  |
| `integrationDetails` | object |  |
| `metadata` | object |  |
| `organization` | object |  |
| `organizationId` | string |  |
| `usage` | object |  |
| `valid` | boolean |  |

## Native endpoint

Through the native Blooio Messaging API, this operation is `GET /me` (base URL `https://backend.blooio.com/v2/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-authentication-context.md) for the provider-specific parameters and requirements.

