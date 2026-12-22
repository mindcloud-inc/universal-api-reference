# Open Charge Map: List Charging Locations Along Route



```
POST https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/list-charging-locations-along-route/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Charge Map `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/list-charging-locations-along-route/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "polyline": "c|peFf`ejVo}@o}@",
    "distance": "1",
    "distanceUnit": "Miles"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openChargeMap/actions/list-charging-locations-along-route/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "polyline": "c|peFf`ejVo}@o}@",
      "distance": "1",
      "distanceUnit": "Miles"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `polyline` | string | yes | Encoded route polyline. Use with distance to search along a route. Default: `c\|peFf`ejVo}@o}@`. Example: `c\|peFf`ejVo}@o}@`. |
| `distance` | number | yes | Search distance around the route polyline. Default: `1`. Example: `1`. |
| `distanceUnit` | list | yes | Distance unit: miles or km. One of: `0`, `1`. Default: `Miles`. Example: `Miles`. |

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
| `AddressInfo` | object |  |
| `Connections` | array<object> |  |
| `DateLastStatusUpdate` | date |  |
| `ID` | number |  |
| `OperatorInfo` | object |  |
| `StatusType` | object |  |
| `UUID` | string |  |

## Native endpoint

Through the native Open Charge Map API, this operation is `GET /poi` (base URL `https://api.openchargemap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-charging-locations-along-route.md) for the provider-specific parameters and requirements.

