# Dashcam: Get Current User

Retrieves the current user from Dashcam.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dashcam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-current-user/run', {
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
      "createdAt": "string",
      "hasOnboarded": true,
      "id": "string",
      "invite": {},
      "isBeta": true,
      "profile": {},
      "role": "string",
      "sub": "string",
      "team": {},
      "tosAccepted": true,
      "tosAcceptedAt": "string",
      "tosAcceptedByIp": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `hasOnboarded` | boolean |  |
| `id` | string |  |
| `invite` | object |  |
| `isBeta` | boolean |  |
| `profile` | object |  |
| `role` | string |  |
| `sub` | string |  |
| `team` | object |  |
| `tosAccepted` | boolean |  |
| `tosAcceptedAt` | string |  |
| `tosAcceptedByIp` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Dashcam API, this operation is `GET /api/v1/whoami` (base URL `https://api.testdriver.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

