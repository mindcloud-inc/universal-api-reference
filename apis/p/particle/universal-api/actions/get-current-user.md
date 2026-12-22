# Particle: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Particle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-current-user/run', {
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
      "accountInfo": {
        "accountType": "string",
        "businessAccount": true,
        "businessCategory": "string",
        "companyName": "Ava Chen",
        "firstName": "Ava",
        "lastName": "Chen"
      },
      "cellularDeviceCount": 1,
      "memberships": [
        {}
      ],
      "mfa": {
        "enabled": true
      },
      "tos": {
        "accepted": true,
        "date": "string",
        "version": 1
      },
      "username": "Ava Chen",
      "wifiDeviceCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountInfo.accountType` | string |  |
| `accountInfo.businessAccount` | boolean |  |
| `accountInfo.businessCategory` | string |  |
| `accountInfo.companyName` | string |  |
| `accountInfo.firstName` | string |  |
| `accountInfo.lastName` | string |  |
| `cellularDeviceCount` | number |  |
| `memberships` | array<object> |  |
| `mfa.enabled` | boolean |  |
| `tos.accepted` | boolean |  |
| `tos.date` | string |  |
| `tos.version` | number |  |
| `username` | string |  |
| `wifiDeviceCount` | number |  |

## Native endpoint

Through the native Particle API, this operation is `GET /v1/user` (base URL `https://api.particle.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

