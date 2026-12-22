# Cin7 Core: Create Sale Fulfillment Pack



```
POST https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/create-sale-fulfillment-pack/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cin7 Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/create-sale-fulfillment-pack/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "status": "string",
    "taskID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/create-sale-fulfillment-pack/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "status": "string",
      "taskID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lines[].productID` | string | no |  |
| `lines[].sKU` | string | no |  |
| `lines[].name` | string | no |  |
| `lines[].location` | string | no |  |
| `lines[].locationID` | string | no |  |
| `lines[].box` | string | no |  |
| `lines[].quantity` | number | no |  |
| `lines[].batchSN` | string | no |  |
| `lines[].expiryDate` | string | no |  |
| `lines[].warrantyRegistrationNumber` | string | no |  |
| `lines[]` | array<object> | no |  |
| `status` | string | yes |  |
| `taskID` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cin7 Core API returns.

## Native endpoint

Through the native Cin7 Core API, this operation is `POST sale/fulfilment/pack` (base URL `https://inventory.dearsystems.com/externalapi/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-sale-fulfillment-pack.md) for the provider-specific parameters and requirements.

