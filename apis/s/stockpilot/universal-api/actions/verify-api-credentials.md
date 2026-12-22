# Stockpilot: Verify API Credentials

Retrieves organization details for the current Stockpilot credentials.

```
POST https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/verify-api-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stockpilot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/verify-api-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/verify-api-credentials/run', {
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
      "features": {
        "accountingConnector": true,
        "apiAccess": true,
        "b2bPortal": true,
        "bestBeforeAlerts": true,
        "createPickingBatch": true,
        "emailCampaign": true,
        "odooConnector": true,
        "productFeed": true,
        "purchaseOrderManagement": true,
        "warehouseManagement": true
      },
      "id": 1,
      "organizationName": "Ava Chen",
      "uniqueId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `features.accountingConnector` | boolean |  |
| `features.apiAccess` | boolean |  |
| `features.b2bPortal` | boolean |  |
| `features.bestBeforeAlerts` | boolean |  |
| `features.createPickingBatch` | boolean |  |
| `features.emailCampaign` | boolean |  |
| `features.odooConnector` | boolean |  |
| `features.productFeed` | boolean |  |
| `features.purchaseOrderManagement` | boolean |  |
| `features.warehouseManagement` | boolean |  |
| `id` | number |  |
| `organizationName` | string |  |
| `uniqueId` | string |  |

## Native endpoint

Through the native Stockpilot API, this operation is `GET /auth/who-is` (base URL `https://api.stockpilot.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-api-credentials.md) for the provider-specific parameters and requirements.

