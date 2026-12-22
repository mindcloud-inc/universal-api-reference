# Fraser Direct: Get inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fraser Direct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupByLot": "N",
    "includeInPick": "N"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupByLot": "N",
      "includeInPick": "N"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupByLot` | list | yes | Required. Use Y to group inventory by lot or N to aggregate across lots. One of: `0`, `1`. Default: `N`. |
| `includeInPick` | list | yes | Required. Use Y to include inventory currently in picking or N to exclude it. One of: `0`, `1`. Default: `N`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupByLot": "string",
      "includeInPick": "string",
      "inventoryItems": [
        {}
      ],
      "recordCount": 1,
      "success": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupByLot` | string |  |
| `includeInPick` | string |  |
| `inventoryItems` | array<object> |  |
| `recordCount` | number |  |
| `success` | string |  |

## Native endpoint

Through the native Fraser Direct API, this operation is `GET /GetInventory` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory.md) for the provider-specific parameters and requirements.

