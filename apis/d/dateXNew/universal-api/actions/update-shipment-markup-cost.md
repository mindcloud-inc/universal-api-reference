# DateX: Update Shipment Markup Cost



```
POST https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/update-shipment-markup-cost/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/update-shipment-markup-cost/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "update.customerFreight": "12.5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/update-shipment-markup-cost/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "update.customerFreight": "12.5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters.orderId` | string | no | Order ID filter used to find the shipment. |
| `filters.orderLookup` | string | no | Order lookup filter used to find the shipment. |
| `filters.shipmentId` | string | no | Shipment ID filter used to find the shipment. |
| `filters.shipmentLookup` | string | no | Shipment lookup filter used to find the shipment. |
| `update.customerFreight` | number | yes | New customer freight markup cost. Example: `12.5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "shipmentId": "string",
      "update": {
        "customerFreight": {
          "from": 1,
          "to": 1
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `shipmentId` | string |  |
| `update.customerFreight.from` | number |  |
| `update.customerFreight.to` | number |  |

## Native endpoint

Through the native DateX API, this operation is `POST shipment/update` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-shipment-markup-cost.md) for the provider-specific parameters and requirements.

