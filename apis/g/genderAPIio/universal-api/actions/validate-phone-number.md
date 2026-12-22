# GenderAPI.io: Validate Phone Number

Retrieves phone validation details from GenderAPI.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/validate-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GenderAPI.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/validate-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/validate-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | string | yes | The phone number to validate in E.164, national, or international format. |
| `address` | string | no | Optional country, region, or city hint used when the number does not include an international country code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "areaCode": "string",
      "country": "string",
      "countryCode": 1,
      "duration": "string",
      "e164": "string",
      "expires": 1,
      "international": "string",
      "isGeographical": true,
      "isPossible": true,
      "isValid": true,
      "location": "string",
      "national": "string",
      "nationalSignificantNumber": "string",
      "numberType": "string",
      "rawInput": "string",
      "regionCode": "string",
      "remaining_credits": 1,
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `areaCode` | string | Detected area code. |
| `country` | string | Full country name. |
| `countryCode` | number | International dialing country code. |
| `duration` | string | Processing time for the request. |
| `e164` | string | Phone number in E.164 format. |
| `expires` | number | Unix timestamp for plan expiration. |
| `international` | string | Formatted international phone number. |
| `isGeographical` | boolean | Whether the number is tied to a geographic area. |
| `isPossible` | boolean | Whether the number could exist structurally. |
| `isValid` | boolean | Whether the number is valid. |
| `location` | string | Detected geographic location. |
| `national` | string | Formatted national phone number. |
| `nationalSignificantNumber` | string | National number without country code. |
| `numberType` | string | The detected phone number type. |
| `rawInput` | string | Original phone number input. |
| `regionCode` | string | ISO 3166-1 alpha-2 region code. |
| `remaining_credits` | number | The number of credits remaining after the request. |
| `status` | boolean | Whether the request was successful. |

## Native endpoint

Through the native GenderAPI.io API, this operation is `POST /api/phone` (base URL `https://api.genderapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-phone-number.md) for the provider-specific parameters and requirements.

