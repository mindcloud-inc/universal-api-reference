# NHTSA vPIC: List WMIs for Manufacturer

Retrieves WMIs for a manufacturer from NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-wmis-for-manufacturer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-wmis-for-manufacturer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "manufacturer": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-wmis-for-manufacturer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "manufacturer": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `manufacturer` | string | no | A manufacturer ID or a full or partial manufacturer name. |
| `manufacturer` | string | yes | Manufacturer name fragment or manufacturer ID. |
| `vehicleType` | string | no | Optional vehicle type ID or full or partial vehicle type name to narrow the WMI results. |
| `vehicleType` | string | no | Optional vehicle type name fragment or vehicle type ID to narrow the WMI list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "createdOn": "string",
      "dateAvailableToPublic": "string",
      "id": 1,
      "name": "Ava Chen",
      "updatedOn": "string",
      "vehicleType": "string",
      "wmi": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `createdOn` | string |  |
| `dateAvailableToPublic` | string |  |
| `id` | number |  |
| `name` | string |  |
| `updatedOn` | string |  |
| `vehicleType` | string |  |
| `wmi` | string |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/GetWMIsForManufacturer/:manufacturer` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-wmis-for-manufacturer.md) for the provider-specific parameters and requirements.

