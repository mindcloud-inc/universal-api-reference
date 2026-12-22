# Extensiv 3PL Warehouse: Update Order Packages

Updates packages for an order in Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-packages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-packages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1,
    "etag": "string",
    "resourceList[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-packages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1,
      "etag": "string",
      "resourceList[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | list<number> | yes | Extensiv order identifier. |
| `etag` | string | yes | Current package ETag from the corresponding GET request, used for optimistic concurrency. |
| `resourceList[]` | array<object> | yes | Complete list of package records to update. |
| `resourceList[].packageId` | number | no | Existing package identifier. |
| `resourceList[].packageTypeId` | number | no | Package type identifier. |
| `resourceList[].length` | number | no | Package length in the facility measurement system. |
| `resourceList[].width` | number | no | Package width in the facility measurement system. |
| `resourceList[].height` | number | no | Package height in the facility measurement system. |
| `resourceList[].weight` | number | no | Package weight in the facility measurement system. |
| `resourceList[].codAmount` | number | no | Cash-on-delivery amount. |
| `resourceList[].insuredAmount` | number | no | Insured amount. |
| `resourceList[].trackingNumber` | string | no | Package tracking number. |
| `resourceList[].createDate` | date | no | Package creation timestamp. |
| `resourceList[].packagecontents[]` | array<object> | no | Contents assigned to the package. |
| `resourceList[].packagecontents[].packageContentId` | number | no | Existing package-content identifier. |
| `resourceList[].packagecontents[].packageId` | number | no | Parent package identifier. |
| `resourceList[].packagecontents[].orderItemId` | number | no | Order item identifier. |
| `resourceList[].packagecontents[].receiveItemId` | number | no | Receive item identifier. |
| `resourceList[].packagecontents[].orderItemPickExceptionId` | number | no | Optional order item pick exception identifier. |
| `resourceList[].packagecontents[].qty` | number | no | Quantity assigned to the package. |
| `resourceList[].packagecontents[].lotNumber` | string | no | Lot number. |
| `resourceList[].packagecontents[].serialNumber` | string | no | Serial number. |
| `resourceList[].packagecontents[].createDate` | date | no | Package-content creation timestamp. |
| `resourceList[].packagecontents[].serialNumbers[]` | array<string> | no | Serial numbers assigned to the package content. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deleteAllContents` | boolean | no | Whether Extensiv should delete existing package contents before applying the submitted package data. Default: `true`. |
| `calculateWeight` | boolean | no | Whether Extensiv should calculate package weight. Default: `false`. |
| `calculateDims` | boolean | no | Whether Extensiv should calculate package dimensions. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "height": 1,
      "length": 1,
      "packageId": 1,
      "trackingNumber": "string",
      "weight": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `height` | number | Package height. |
| `length` | number | Package length. |
| `packageId` | number | Package identifier. |
| `trackingNumber` | string | Package tracking number. |
| `weight` | number | Package weight. |
| `width` | number | Package width. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /orders/:order_id/packages` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-order-packages.md) for the provider-specific parameters and requirements.

