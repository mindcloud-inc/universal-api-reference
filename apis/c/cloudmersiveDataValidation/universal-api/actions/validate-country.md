# Cloudmersive Data Validation: Validate Country

Validates country information with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-country/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-country/run', {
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
| `input` | object | yes | Country validation request object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CountryFullName": "Ava Chen",
      "CurrencyEnglishName": "Ava Chen",
      "CurrencySymbol": "string",
      "FIPSTwoLetterCode": "string",
      "IsEuropeanUnionMember": true,
      "ISOCurrencyCode": "string",
      "ISOTwoLetterCode": "string",
      "Region": "string",
      "Subregion": "string",
      "Successful": true,
      "ThreeLetterCode": "string",
      "Timezones": [
        {
          "BaseUTCOffset": "string",
          "Name": "Ava Chen",
          "Now": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CountryFullName` | string |  |
| `CurrencyEnglishName` | string |  |
| `CurrencySymbol` | string |  |
| `FIPSTwoLetterCode` | string |  |
| `IsEuropeanUnionMember` | boolean |  |
| `ISOCurrencyCode` | string |  |
| `ISOTwoLetterCode` | string |  |
| `Region` | string |  |
| `Subregion` | string |  |
| `Successful` | boolean |  |
| `ThreeLetterCode` | string |  |
| `Timezones` | array<object> |  |
| `Timezones[].BaseUTCOffset` | string |  |
| `Timezones[].Name` | string |  |
| `Timezones[].Now` | date |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/address/country` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-country.md) for the provider-specific parameters and requirements.

