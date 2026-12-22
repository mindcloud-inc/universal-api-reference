# Motive: List vehicles



```
POST https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-vehicles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Motive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-vehicles/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-vehicles/run', {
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
| `updatedAfter` | date | no | Return vehicles updated after the given UTC timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availabilityDetails": {
        "availabilityStatus": "string",
        "updatedAt": "string",
        "updatedByUser": {}
      },
      "carbCtcEmissionStatus": {},
      "carbCtcTestEnabled": {},
      "companyId": 1,
      "createdAt": "string",
      "currentDriver": {},
      "driverFacingCamera": 1,
      "eldDevice": {
        "id": 1,
        "identifier": "string",
        "model": "string"
      },
      "fuelType": "string",
      "groupIds": [
        1
      ],
      "id": 1,
      "ifta": true,
      "incabAlertLiveStreamEnable": 1,
      "incabAudioRecording": 1,
      "licensePlateCountryCode": {},
      "licensePlateNumber": "string",
      "licensePlateState": "string",
      "make": "string",
      "metricUnits": true,
      "model": "string",
      "notes": "string",
      "number": "string",
      "permanentDriver": {},
      "preventAutoOdometerEntry": true,
      "registrationExpiryDate": {},
      "status": "string",
      "updatedAt": "string",
      "vin": "string",
      "year": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availabilityDetails.availabilityStatus` | string |  |
| `availabilityDetails.updatedAt` | string |  |
| `availabilityDetails.updatedByUser` | object |  |
| `carbCtcEmissionStatus` | object |  |
| `carbCtcTestEnabled` | object |  |
| `companyId` | number |  |
| `createdAt` | string |  |
| `currentDriver` | object |  |
| `driverFacingCamera` | number |  |
| `eldDevice.id` | number |  |
| `eldDevice.identifier` | string |  |
| `eldDevice.model` | string |  |
| `fuelType` | string |  |
| `groupIds[]` | number |  |
| `id` | number |  |
| `ifta` | boolean |  |
| `incabAlertLiveStreamEnable` | number |  |
| `incabAudioRecording` | number |  |
| `licensePlateCountryCode` | object |  |
| `licensePlateNumber` | string |  |
| `licensePlateState` | string |  |
| `make` | string |  |
| `metricUnits` | boolean |  |
| `model` | string |  |
| `notes` | string |  |
| `number` | string |  |
| `permanentDriver` | object |  |
| `preventAutoOdometerEntry` | boolean |  |
| `registrationExpiryDate` | object |  |
| `status` | string |  |
| `updatedAt` | string |  |
| `vin` | string |  |
| `year` | string |  |

## Native endpoint

Through the native Motive API, this operation is `GET /v1/vehicles` (base URL `https://api.gomotive.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vehicles.md) for the provider-specific parameters and requirements.

