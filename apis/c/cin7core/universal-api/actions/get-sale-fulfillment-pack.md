# Cin7 Core: Get Sale Fulfillment Pack



```
POST https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/get-sale-fulfillment-pack/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cin7 Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/get-sale-fulfillment-pack/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "TaskID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/get-sale-fulfillment-pack/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "TaskID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `TaskID` | string | yes |  |
| `IncludeProductInfo` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lines": [
        {
          "batchSN": {},
          "box": "string",
          "expiryDate": {},
          "location": "string",
          "locationID": "string",
          "name": "Ava Chen",
          "nonInventory": true,
          "productID": "string",
          "quantity": 1,
          "sku": "string",
          "warrantyRegistrationNumber": {}
        }
      ],
      "status": "string",
      "taskID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lines[].batchSN` | object |  |
| `lines[].box` | string |  |
| `lines[].expiryDate` | object |  |
| `lines[].location` | string |  |
| `lines[].locationID` | string |  |
| `lines[].name` | string |  |
| `lines[].nonInventory` | boolean |  |
| `lines[].productID` | string |  |
| `lines[].quantity` | number |  |
| `lines[].sku` | string |  |
| `lines[].warrantyRegistrationNumber` | object |  |
| `status` | string |  |
| `taskID` | string |  |

## Native endpoint

Through the native Cin7 Core API, this operation is `GET sale/fulfilment/pack` (base URL `https://inventory.dearsystems.com/externalapi/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sale-fulfillment-pack.md) for the provider-specific parameters and requirements.

