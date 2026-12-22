# Fleetio: Retrieve Meter Entry

Retrieves a specific meter entry from Fleetio.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-meter-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-meter-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetio/actions/retrieve-meter-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The id of the relevant record |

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
      "meterType": {},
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
| `meterType` | object |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `value` | string |  |
| `vehicleId` | number |  |
| `void` | boolean |  |

## Native endpoint

Through the native Fleetio API, this operation is `GET meter_entries/:id` (base URL `https://secure.fleetio.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-meter-entry.md) for the provider-specific parameters and requirements.

