# DateX (Legacy): List Shipping Details



```
POST https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-shipping-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX (Legacy) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-shipping-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-shipping-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exclude.user_defined_fields` | boolean | no | Default: `True`. |
| `filters` | object | no |  |
| `filters.order_ids[]` | array<number> | no |  |
| `exclude` | object | no |  |
| `filters.order_lookups[]` | array<string> | no |  |
| `filters.shipment_ids[]` | array<number> | no |  |
| `filters.shipment_lookups[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "shipment": {
        "carrier": "string",
        "carrierService": "string",
        "id": 1,
        "lookup": "string",
        "trackingNumber": "string"
      },
      "shippingContainers": [
        {
          "contents": [
            {}
          ],
          "dimensionUom": "string",
          "height": 1,
          "id": 1,
          "length": 1,
          "lookup": "string",
          "trackingNumber": "string",
          "weight": 1,
          "weightUom": "string",
          "width": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `shipment.carrier` | string |  |
| `shipment.carrierService` | string |  |
| `shipment.id` | number |  |
| `shipment.lookup` | string |  |
| `shipment.trackingNumber` | string |  |
| `shippingContainers[].contents` | array<object> |  |
| `shippingContainers[].dimensionUom` | string |  |
| `shippingContainers[].height` | number |  |
| `shippingContainers[].id` | number |  |
| `shippingContainers[].length` | number |  |
| `shippingContainers[].lookup` | string |  |
| `shippingContainers[].trackingNumber` | string |  |
| `shippingContainers[].weight` | number |  |
| `shippingContainers[].weightUom` | string |  |
| `shippingContainers[].width` | number |  |

## Native endpoint

Through the native DateX (Legacy) API, this operation is `POST shipments/shipping_details/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-shipping-details.md) for the provider-specific parameters and requirements.

