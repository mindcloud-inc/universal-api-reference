# NHTSA vPIC: Decode VIN Values Extended

Retrieves extended flat decoded VIN values from NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/decode-vin-values-extended/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/decode-vin-values-extended/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vin": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/decode-vin-values-extended/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vin": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelYear` | string | no | Optional model year to improve decoding accuracy for current or pre-1980 VINs. |
| `vin` | string | no | The VIN to decode. Partial VINs are also supported. |
| `vin` | string | yes | Vehicle Identification Number to decode in extended flat format. Partial VINs are supported with a * placeholder. |
| `modelYear` | number | no | Optional model year used to improve VIN decoding accuracy, especially for partial VINs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bodyClass": "string",
      "doors": "string",
      "driveType": "string",
      "errorCode": "string",
      "errorText": "string",
      "make": "string",
      "makeID": "string",
      "manufacturer": "string",
      "manufacturerId": "string",
      "model": "string",
      "modelID": "string",
      "modelYear": "string",
      "plantCity": "string",
      "plantCountry": "string",
      "trim": "string",
      "vehicleType": "string",
      "vin": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bodyClass` | string |  |
| `doors` | string |  |
| `driveType` | string |  |
| `errorCode` | string |  |
| `errorText` | string |  |
| `make` | string |  |
| `makeID` | string |  |
| `manufacturer` | string |  |
| `manufacturerId` | string |  |
| `model` | string |  |
| `modelID` | string |  |
| `modelYear` | string |  |
| `plantCity` | string |  |
| `plantCountry` | string |  |
| `trim` | string |  |
| `vehicleType` | string |  |
| `vin` | string |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/DecodeVinValuesExtended/:vin` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/decode-vin-values-extended.md) for the provider-specific parameters and requirements.

