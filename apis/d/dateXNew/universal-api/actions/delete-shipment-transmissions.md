# DateX: Delete Shipment Transmissions



```
POST https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/delete-shipment-transmissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/delete-shipment-transmissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shipmentIds[]": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/delete-shipment-transmissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shipmentIds[]": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shipmentIds[]` | array<number> | yes | Shipment IDs whose transmissions should be deleted. Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "shipmentId": 1,
      "succeeded": true,
      "transmissionsDeleted": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `shipmentId` | number |  |
| `succeeded` | boolean |  |
| `transmissionsDeleted` | number |  |

## Native endpoint

Through the native DateX API, this operation is `POST sales_orders/shipments/transmissions/delete` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-shipment-transmissions.md) for the provider-specific parameters and requirements.

