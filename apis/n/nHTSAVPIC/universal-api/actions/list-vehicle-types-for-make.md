# NHTSA vPIC: List Vehicle Types for Make

Retrieves vehicle types for a make from NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-vehicle-types-for-make/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-vehicle-types-for-make/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "make": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-vehicle-types-for-make/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "make": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `make` | string | yes | Make name fragment, such as mercedes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "makeId": 1,
      "makeName": "Ava Chen",
      "vehicleTypeId": 1,
      "vehicleTypeName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `makeId` | number |  |
| `makeName` | string |  |
| `vehicleTypeId` | number |  |
| `vehicleTypeName` | string |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/GetVehicleTypesForMake/:make` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vehicle-types-for-make.md) for the provider-specific parameters and requirements.

