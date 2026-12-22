# Easyship: List Shipment Trackings

Retrieves shipment tracking history from Easyship.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-shipment-trackings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easyship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-shipment-trackings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-shipment-trackings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "destinationCountryAlpha2": "string",
      "easyshipShipmentId": "string",
      "etaDate": "string",
      "originCountryAlpha2": "string",
      "platformOrderNumber": "string",
      "status": "string",
      "trackingPageUrl": "https://example.com",
      "trackings": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destinationCountryAlpha2` | string |  |
| `easyshipShipmentId` | string |  |
| `etaDate` | string |  |
| `originCountryAlpha2` | string |  |
| `platformOrderNumber` | string |  |
| `status` | string |  |
| `trackingPageUrl` | string |  |
| `trackings[]` | array<object> |  |

## Native endpoint

Through the native Easyship API, this operation is `GET /shipments/trackings` (base URL `https://public-api.easyship.com/2024-09`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shipment-trackings.md) for the provider-specific parameters and requirements.

