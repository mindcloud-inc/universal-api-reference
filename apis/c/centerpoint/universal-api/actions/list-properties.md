# Centerpoint: List Properties



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-properties/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-properties/run', {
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
| `sort` | string | no | An special argument to sort by selected attribute, use no opperators for ascending order and a minus operator for descending order and input the attribute next to it. e.g. "-createdAt" |
| `filter[updated_at][gt]` | string | no |  |
| `include` | string | no | e.g. = manager,company,primaryContractor,location,integrationRelations |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[properties]` | string | no | Optional fields properties query parameter. |
| `fields[profiles]` | string | no | Optional fields profiles query parameter. |
| `fields[companies]` | string | no | Optional fields companies query parameter. |
| `fields[locations]` | string | no | Optional fields locations query parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "accountId": 1,
        "closeRate": {},
        "combinedMeasurement": "string",
        "companyId": 1,
        "county": "string",
        "createdAt": "string",
        "custom": {
          "kkclevel": {},
          "primaryonsitecontact": {},
          "roofaccess": {},
          "stagingandparkinglocation": {}
        },
        "customWithLabels": {
          "maintenancePlanLevel": {},
          "primaryOnsiteContact": {},
          "roofAccess": {},
          "stagingAndParkingLocation": {}
        },
        "deletedAt": {},
        "externalId": "string",
        "importId": {},
        "isVisible": true,
        "latitude": 1,
        "locality": "string",
        "locationId": 1,
        "longitude": 1,
        "managerId": {},
        "name": "Ava Chen",
        "postalCode": "string",
        "primaryBuildingId": 1,
        "primaryContractorId": {},
        "recentActivity": "string",
        "region": "string",
        "squares": 1,
        "streetAddress": "string",
        "subpremise": {},
        "timezone": "string",
        "updatedAt": "string",
        "uuid": "string",
        "weightedAverageScore": {}
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.accountId` | number |  |
| `attributes.closeRate` | object |  |
| `attributes.combinedMeasurement` | string |  |
| `attributes.companyId` | number |  |
| `attributes.county` | string |  |
| `attributes.createdAt` | string |  |
| `attributes.custom.kkclevel` | object |  |
| `attributes.custom.primaryonsitecontact` | object |  |
| `attributes.custom.roofaccess` | object |  |
| `attributes.custom.stagingandparkinglocation` | object |  |
| `attributes.customWithLabels.maintenancePlanLevel` | object |  |
| `attributes.customWithLabels.primaryOnsiteContact` | object |  |
| `attributes.customWithLabels.roofAccess` | object |  |
| `attributes.customWithLabels.stagingAndParkingLocation` | object |  |
| `attributes.deletedAt` | object |  |
| `attributes.externalId` | string |  |
| `attributes.importId` | object |  |
| `attributes.isVisible` | boolean |  |
| `attributes.latitude` | number |  |
| `attributes.locality` | string |  |
| `attributes.locationId` | number |  |
| `attributes.longitude` | number |  |
| `attributes.managerId` | object |  |
| `attributes.name` | string |  |
| `attributes.postalCode` | string |  |
| `attributes.primaryBuildingId` | number |  |
| `attributes.primaryContractorId` | object |  |
| `attributes.recentActivity` | string |  |
| `attributes.region` | string |  |
| `attributes.squares` | number |  |
| `attributes.streetAddress` | string |  |
| `attributes.subpremise` | object |  |
| `attributes.timezone` | string |  |
| `attributes.updatedAt` | string |  |
| `attributes.uuid` | string |  |
| `attributes.weightedAverageScore` | object |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET properties` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-properties.md) for the provider-specific parameters and requirements.

