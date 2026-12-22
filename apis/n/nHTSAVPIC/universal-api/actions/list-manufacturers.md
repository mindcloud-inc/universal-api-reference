# NHTSA vPIC: List Manufacturers

Retrieves manufacturers from NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-manufacturers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-manufacturers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/list-manufacturers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `manufacturerType` | string | no | Optional manufacturer type name or partial name to narrow the manufacturer list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "mfrCommonName": "Ava Chen",
      "mfrID": 1,
      "mfrName": "Ava Chen",
      "vehicleTypes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `mfrCommonName` | string |  |
| `mfrID` | number |  |
| `mfrName` | string |  |
| `vehicleTypes` | array<object> |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/GetAllManufacturers` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-manufacturers.md) for the provider-specific parameters and requirements.

