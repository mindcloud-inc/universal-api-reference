# Vercel: Get User

Retrieves the authenticated user from Vercel.

```
POST https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vercel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-user/run', {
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
      "avatar": {},
      "billing": {
        "address": {},
        "cancelation": {},
        "currency": "string",
        "email": {},
        "language": {},
        "name": {},
        "period": {},
        "plan": "string",
        "platform": "string",
        "status": "string",
        "tax": {},
        "trial": {}
      },
      "createdAt": 1,
      "dataCache": {
        "excessBillingEnabled": true
      },
      "defaultTeamId": "string",
      "email": "ava@example.com",
      "hasTrialAvailable": true,
      "id": "string",
      "name": {},
      "remoteCaching": {
        "enabled": true
      },
      "resourceConfig": {
        "concurrentBuilds": 1
      },
      "softBlock": {},
      "stagingPrefix": "string",
      "username": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | object |  |
| `billing.address` | object |  |
| `billing.cancelation` | object |  |
| `billing.currency` | string |  |
| `billing.email` | object |  |
| `billing.language` | object |  |
| `billing.name` | object |  |
| `billing.period` | object |  |
| `billing.plan` | string |  |
| `billing.platform` | string |  |
| `billing.status` | string |  |
| `billing.tax` | object |  |
| `billing.trial` | object |  |
| `createdAt` | number |  |
| `dataCache.excessBillingEnabled` | boolean |  |
| `defaultTeamId` | string |  |
| `email` | string |  |
| `hasTrialAvailable` | boolean |  |
| `id` | string |  |
| `name` | object |  |
| `remoteCaching.enabled` | boolean |  |
| `resourceConfig.concurrentBuilds` | number |  |
| `softBlock` | object |  |
| `stagingPrefix` | string |  |
| `username` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Vercel API, this operation is `GET /v2/user` (base URL `https://api.vercel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

