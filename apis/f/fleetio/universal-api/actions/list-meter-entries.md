# Fleetio: List Meter Entries

Retrieves a list of meter entries from Fleetio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-meter-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-meter-entries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/list-meter-entries/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "autoVoidedAt": {},
      "category": {},
      "createdAt": "string",
      "date": "string",
      "gpsProvider": "string",
      "id": 1,
      "meterableId": {},
      "meterableType": {},
      "meterType": "string",
      "type": "string",
      "updatedAt": "string",
      "value": "string",
      "vehicleId": 1,
      "void": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoVoidedAt` | object |  |
| `category` | object |  |
| `createdAt` | string |  |
| `date` | string |  |
| `gpsProvider` | string |  |
| `id` | number |  |
| `meterableId` | object |  |
| `meterableType` | object |  |
| `meterType` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `value` | string |  |
| `vehicleId` | number |  |
| `void` | boolean |  |

## Native endpoint

Through the native Fleetio API, this operation is `GET meter_entries` (base URL `https://secure.fleetio.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-meter-entries.md) for the provider-specific parameters and requirements.

