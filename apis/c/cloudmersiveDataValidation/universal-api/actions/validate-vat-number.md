# Cloudmersive Data Validation: Validate VAT Number

Validates a VAT number with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-vat-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-vat-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-vat-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | object | yes | VAT lookup request object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BusinessAddress": "string",
      "BusinessBuilding": "string",
      "BusinessCity": "string",
      "BusinessCountry": "string",
      "BusinessName": "Ava Chen",
      "BusinessPostalCode": "string",
      "BusinessStateOrProvince": "string",
      "BusinessStreet": "string",
      "BusinessStreetNumber": "string",
      "CountryCode": "string",
      "IsValid": true,
      "VatNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BusinessAddress` | string |  |
| `BusinessBuilding` | string |  |
| `BusinessCity` | string |  |
| `BusinessCountry` | string |  |
| `BusinessName` | string |  |
| `BusinessPostalCode` | string |  |
| `BusinessStateOrProvince` | string |  |
| `BusinessStreet` | string |  |
| `BusinessStreetNumber` | string |  |
| `CountryCode` | string |  |
| `IsValid` | boolean |  |
| `VatNumber` | string |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/vat/lookup` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-vat-number.md) for the provider-specific parameters and requirements.

