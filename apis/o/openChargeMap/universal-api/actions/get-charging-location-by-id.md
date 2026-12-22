# Open Charge Map: Get Charging Location By ID



```
POST https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-charging-location-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Charge Map `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-charging-location-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chargePointId": "487642"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/get-charging-location-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chargePointId": "487642"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chargePointId` | string | yes | Exact match on a given OCM POI ID. Comma-separated IDs are supported by Open Charge Map. Default: `487642`. Example: `487642`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AddressInfo": {},
      "Connections": [
        {}
      ],
      "DateLastStatusUpdate": "2026-05-07T12:00:00.000Z",
      "ID": 1,
      "OperatorInfo": {},
      "StatusType": {},
      "UUID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AddressInfo` | object | Charging location address and coordinates. |
| `Connections` | array<object> | Available charging connections. |
| `DateLastStatusUpdate` | date | Last status update timestamp. |
| `ID` | number | Open Charge Map POI ID. |
| `OperatorInfo` | object | Charging location operator details. |
| `StatusType` | object | Operational status metadata. |
| `UUID` | string | Open Charge Map POI UUID. |

## Native endpoint

Through the native Open Charge Map API, this operation is `GET /poi` (base URL `https://api.openchargemap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-charging-location-by-id.md) for the provider-specific parameters and requirements.

