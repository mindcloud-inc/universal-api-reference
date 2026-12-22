# TikHub: Get TikHub User Info

Retrieves the current TikHub user info.

```
POST https://connect.mindcloud.co/v2/universal/apps/tikHub/actions/get-tik-hub-user-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TikHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikHub/actions/get-tik-hub-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikHub/actions/get-tik-hub-user-info/run', {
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
      "apiKeyData": {
        "apiKeyName": "Ava Chen",
        "apiKeyScopes": [
          "string"
        ],
        "apiKeyStatus": 1,
        "createdAt": "2026-05-07T12:00:00.000Z"
      },
      "code": 1,
      "router": "string",
      "userData": {
        "accountDisabled": true,
        "balance": 1,
        "email": "ava@example.com",
        "emailVerified": true,
        "freeCredit": 1,
        "isActive": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKeyData.apiKeyName` | string |  |
| `apiKeyData.apiKeyScopes[]` | string |  |
| `apiKeyData.apiKeyStatus` | number |  |
| `apiKeyData.createdAt` | date |  |
| `code` | number |  |
| `router` | string |  |
| `userData.accountDisabled` | boolean |  |
| `userData.balance` | number |  |
| `userData.email` | string |  |
| `userData.emailVerified` | boolean |  |
| `userData.freeCredit` | number |  |
| `userData.isActive` | boolean |  |

## Native endpoint

Through the native TikHub API, this operation is `GET /api/v1/tikhub/user/get_user_info` (base URL `https://api.tikhub.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tik-hub-user-info.md) for the provider-specific parameters and requirements.

