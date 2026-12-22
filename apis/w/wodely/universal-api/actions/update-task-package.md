# Wodely: Update Task Package



```
POST https://connect.mindcloud.co/v2/universal/apps/wodely/actions/update-task-package/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wodely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wodely/actions/update-task-package/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": "12345",
    "taskGuid": "your-task-guid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wodely/actions/update-task-package/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": "12345",
      "taskGuid": "your-task-guid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | number | yes | Package identifier returned by Wodely. Example: `12345`. |
| `taskGuid` | string | yes | Task identifier for the package. Example: `your-task-guid`. |
| `productId` | string | no | Product Id or item Id |
| `productDesc` | string | no | Short description of the item |
| `orderId` | string | no | Order Id |
| `quantity` | number | no | Shipping Quantity |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `weight` | number | no | Total Weight |
| `price` | number | no | Line Total |
| `packageTypeId` | number | no | Package type Id |
| `labelId` | string | no | Label or barcode |
| `field1` | string | no | Custom Field 1 |
| `field2` | string | no | Custom Field 2 |
| `field3` | string | no | Custom Field 3 |
| `field4` | string | no | Custom Field 4 |
| `field5` | string | no | Custom Field 5 |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field1": "string",
      "field2": "string",
      "field3": "string",
      "field4": "string",
      "field5": "string",
      "id": 1,
      "labelId": "string",
      "orderId": "string",
      "packageTypeDesc": "string",
      "packageTypeId": 1,
      "price": 1,
      "productDesc": "string",
      "productId": "string",
      "quantity": 1,
      "taskId": 1,
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field1` | string | Custom field 1. |
| `field2` | string | Custom field 2. |
| `field3` | string | Custom field 3. |
| `field4` | string | Custom field 4. |
| `field5` | string | Custom field 5. |
| `id` | number | Package identifier. |
| `labelId` | string | Package label or barcode identifier. |
| `orderId` | string | Order identifier associated with the package. |
| `packageTypeDesc` | string | Package type description. |
| `packageTypeId` | number | Package type identifier. |
| `price` | number | Package price or line total. |
| `productDesc` | string | Package product description. |
| `productId` | string | Product or item identifier. |
| `quantity` | number | Package quantity. |
| `taskId` | number | Numeric task identifier linked to the package. |
| `weight` | number | Package weight. |

## Native endpoint

Through the native Wodely API, this operation is `PUT /v2/taskPackages/[:packageId]` (base URL `https://api.wodely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task-package.md) for the provider-specific parameters and requirements.

