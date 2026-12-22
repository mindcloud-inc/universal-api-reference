# bitFit Asset Management Software: Get Inventory Rule



```
POST https://connect.mindcloud.co/v2/universal/apps/bitFitAssetManagementSoftware/actions/get-inventory-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a bitFit Asset Management Software `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitFitAssetManagementSoftware/actions/get-inventory-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitFitAssetManagementSoftware/actions/get-inventory-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The BitFit inventory rule ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "item": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item` | object | The requested BitFit inventory rule. |

## Native endpoint

Through the native bitFit Asset Management Software API, this operation is `GET /v2/inventory_rules/:id` (base URL `https://api-assets.bitfit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory-rule.md) for the provider-specific parameters and requirements.

