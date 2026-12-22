# Fabric: Get User Subscription

Retrieves your subscription from Fabric.

```
POST https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-user-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fabric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-user-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-user-subscription/run', {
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
      "billingCycle": "string",
      "creditOperationCosts": {},
      "creditTopupAt": "string",
      "entitlements": {},
      "hasDefaultPaymentMethod": true,
      "isFreeTrialAvailable": true,
      "planStoreId": "string",
      "planStoreType": "string",
      "status": "string",
      "tier": "string",
      "trialEndingAt": "string",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingCycle` | string |  |
| `creditOperationCosts` | object |  |
| `creditTopupAt` | string |  |
| `entitlements` | object |  |
| `hasDefaultPaymentMethod` | boolean |  |
| `isFreeTrialAvailable` | boolean |  |
| `planStoreId` | string |  |
| `planStoreType` | string |  |
| `status` | string |  |
| `tier` | string |  |
| `trialEndingAt` | string |  |
| `usage` | object |  |

## Native endpoint

Through the native Fabric API, this operation is `GET /v2/subscriptions` (base URL `https://api.fabric.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-subscription.md) for the provider-specific parameters and requirements.

