# Melo: Get Search

Retrieves details for an existing search from Melo.

```
POST https://connect.mindcloud.co/v2/universal/apps/melo/actions/get-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Melo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/melo/actions/get-search/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/melo/actions/get-search/run', {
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
| `id` | string | yes | Search resource identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "advertPriceMax": {},
      "advertPriceMin": {},
      "bedroomMin": {},
      "budgetMax": 1,
      "budgetMin": {},
      "createdAt": "string",
      "endpointRecipient": {},
      "eventEndpoint": {},
      "furnished": {},
      "geoShapes": {},
      "hidePropertyContact": true,
      "includedDepartments": [
        {
          "chefLieu": "string",
          "departmentCode": "string",
          "name": "Ava Chen",
          "nameClean": "Ava Chen"
        }
      ],
      "initiatedFromDashboard": true,
      "landSurfaceMax": {},
      "landSurfaceMin": {},
      "lastAlertAt": {},
      "lat": {},
      "lon": {},
      "notificationEnabled": true,
      "notificationRecipient": {},
      "pricePerMeterMax": {},
      "pricePerMeterMin": {},
      "propertyTypes": [
        1
      ],
      "radius": {},
      "roomMin": {},
      "surfaceMax": {},
      "surfaceMin": {},
      "title": "string",
      "token": "string",
      "transactionType": 1,
      "updatedAt": "string",
      "user": "string",
      "withCoherentPrice": true,
      "withVirtualTour": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `advertPriceMax` | object |  |
| `advertPriceMin` | object |  |
| `bedroomMin` | object |  |
| `budgetMax` | number |  |
| `budgetMin` | object |  |
| `createdAt` | string |  |
| `endpointRecipient` | object |  |
| `eventEndpoint` | object |  |
| `furnished` | object |  |
| `geoShapes` | object |  |
| `hidePropertyContact` | boolean |  |
| `includedDepartments[].chefLieu` | string |  |
| `includedDepartments[].departmentCode` | string |  |
| `includedDepartments[].name` | string |  |
| `includedDepartments[].nameClean` | string |  |
| `initiatedFromDashboard` | boolean |  |
| `landSurfaceMax` | object |  |
| `landSurfaceMin` | object |  |
| `lastAlertAt` | object |  |
| `lat` | object |  |
| `lon` | object |  |
| `notificationEnabled` | boolean |  |
| `notificationRecipient` | object |  |
| `pricePerMeterMax` | object |  |
| `pricePerMeterMin` | object |  |
| `propertyTypes[]` | number |  |
| `radius` | object |  |
| `roomMin` | object |  |
| `surfaceMax` | object |  |
| `surfaceMin` | object |  |
| `title` | string |  |
| `token` | string |  |
| `transactionType` | number |  |
| `updatedAt` | string |  |
| `user` | string |  |
| `withCoherentPrice` | boolean |  |
| `withVirtualTour` | object |  |

## Native endpoint

Through the native Melo API, this operation is `GET /searches/:id` (base URL `https://preprod-api.notif.immo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-search.md) for the provider-specific parameters and requirements.

