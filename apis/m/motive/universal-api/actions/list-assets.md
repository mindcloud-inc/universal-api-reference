# Motive: List assets



```
POST https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Motive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-assets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-assets/run', {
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
| `name` | string | no | Filter assets by name. |
| `status` | string | no | Filter assets by status. |
| `exactMatch` | boolean | no | Require exact-casing name matches. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asset": {
        "assetGateway": {
          "active": true,
          "id": 1,
          "identifier": "string"
        },
        "availabilityDetails": {
          "availabilityStatus": "string",
          "updatedAt": "string",
          "updatedByUser": {}
        },
        "axle": {},
        "customType": {},
        "gawr": 1,
        "groupIds": [
          1
        ],
        "gvwr": 1,
        "id": 1,
        "leased": {},
        "length": {},
        "lengthMetricUnits": true,
        "licensePlateNumber": {},
        "licensePlateState": {},
        "make": "string",
        "model": "string",
        "name": "Ava Chen",
        "notes": {},
        "status": "string",
        "type": "string",
        "vin": "string",
        "weightMetricUnits": true,
        "year": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asset.assetGateway.active` | boolean |  |
| `asset.assetGateway.id` | number |  |
| `asset.assetGateway.identifier` | string |  |
| `asset.availabilityDetails.availabilityStatus` | string |  |
| `asset.availabilityDetails.updatedAt` | string |  |
| `asset.availabilityDetails.updatedByUser` | object |  |
| `asset.axle` | object |  |
| `asset.customType` | object |  |
| `asset.gawr` | number |  |
| `asset.groupIds[]` | number |  |
| `asset.gvwr` | number |  |
| `asset.id` | number |  |
| `asset.leased` | object |  |
| `asset.length` | object |  |
| `asset.lengthMetricUnits` | boolean |  |
| `asset.licensePlateNumber` | object |  |
| `asset.licensePlateState` | object |  |
| `asset.make` | string |  |
| `asset.model` | string |  |
| `asset.name` | string |  |
| `asset.notes` | object |  |
| `asset.status` | string |  |
| `asset.type` | string |  |
| `asset.vin` | string |  |
| `asset.weightMetricUnits` | boolean |  |
| `asset.year` | string |  |

## Native endpoint

Through the native Motive API, this operation is `GET /v1/assets` (base URL `https://api.gomotive.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assets.md) for the provider-specific parameters and requirements.

