# XPS Ship: Search Shipments

Finds booked shipments in XPS Ship by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/search-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XPS Ship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/search-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/search-shipments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | yes | Shipment search keyword. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookNumber": "string",
      "carrierCode": "string",
      "orderIds": [
        "string"
      ],
      "packageTypeCode": "string",
      "serviceCode": "string",
      "shipmentDate": "string",
      "shipments": [
        {}
      ],
      "trackingNumber": "string",
      "trackingNumbers": [
        "string"
      ],
      "voided": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookNumber` | string |  |
| `carrierCode` | string |  |
| `orderIds` | array<string> |  |
| `packageTypeCode` | string |  |
| `serviceCode` | string |  |
| `shipmentDate` | string |  |
| `shipments` | array<object> |  |
| `trackingNumber` | string |  |
| `trackingNumbers` | array<string> |  |
| `voided` | boolean |  |

## Native endpoint

Through the native XPS Ship API, this operation is `POST /restapi/v1/customers/:customerId/searchShipments` (base URL `https://xpsshipper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-shipments.md) for the provider-specific parameters and requirements.

