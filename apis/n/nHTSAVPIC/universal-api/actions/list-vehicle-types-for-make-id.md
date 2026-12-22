# NHTSA vPIC: List Vehicle Types for Make ID

Retrieves vehicle types for a make ID from NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-vehicle-types-for-make-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-vehicle-types-for-make-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "makeId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-vehicle-types-for-make-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "makeId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `makeId` | number | yes | Exact make ID from the vPIC dataset. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `vehicleTypeId` | number |  |
| `vehicleTypeName` | string |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/GetVehicleTypesForMakeId/:makeId` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vehicle-types-for-make-id.md) for the provider-specific parameters and requirements.

