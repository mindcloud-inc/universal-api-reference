# NHTSA vPIC: Get Manufacturer Details

Retrieves manufacturer details from NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/get-manufacturer-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/get-manufacturer-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/get-manufacturer-details/run', {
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
| `manufacturer` | string | yes | Manufacturer name fragment or manufacturer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "address2": "string",
      "city": "string",
      "contactEmail": "ava@example.com",
      "contactFax": "string",
      "contactPhone": "string",
      "country": "string",
      "dBAs": "string",
      "equipmentItems": [
        {}
      ],
      "lastUpdated": "string",
      "manufacturerTypes": [
        {}
      ],
      "mfrCommonName": "Ava Chen",
      "mfrID": 1,
      "mfrName": "Ava Chen",
      "otherManufacturerDetails": "string",
      "postalCode": "string",
      "primaryProduct": "string",
      "principalFirstName": "Ava",
      "principalLastName": "Chen",
      "principalPosition": "string",
      "stateProvince": "string",
      "submittedName": "Ava Chen",
      "submittedOn": "string",
      "submittedPosition": "string",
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
| `address` | string |  |
| `address2` | string |  |
| `city` | string |  |
| `contactEmail` | string |  |
| `contactFax` | string |  |
| `contactPhone` | string |  |
| `country` | string |  |
| `dBAs` | string |  |
| `equipmentItems` | array<object> |  |
| `lastUpdated` | string |  |
| `manufacturerTypes` | array<object> |  |
| `mfrCommonName` | string |  |
| `mfrID` | number |  |
| `mfrName` | string |  |
| `otherManufacturerDetails` | string |  |
| `postalCode` | string |  |
| `primaryProduct` | string |  |
| `principalFirstName` | string |  |
| `principalLastName` | string |  |
| `principalPosition` | string |  |
| `stateProvince` | string |  |
| `submittedName` | string |  |
| `submittedOn` | string |  |
| `submittedPosition` | string |  |
| `vehicleTypes` | array<object> |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/GetManufacturerDetails/:manufacturer` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-manufacturer-details.md) for the provider-specific parameters and requirements.

