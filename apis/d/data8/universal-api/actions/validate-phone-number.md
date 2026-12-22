# Data8: Validate Phone Number

Validates a phone number with Data8.

```
POST https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "telephoneNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "telephoneNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `telephoneNumber` | string | yes | The telephone number to validate. |
| `defaultCountry` | string | no | Country code to assume when the number has no international dialling code. |
| `options` | object | no | Optional settings that control validation behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Result": {
        "CountryCode": "string",
        "Provider": "string",
        "TelephoneNumber": "string",
        "ValidationLevel": "string",
        "ValidationResult": "string"
      },
      "Status": {
        "CreditsRemaining": 1,
        "ErrorMessage": "string",
        "Success": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Result.CountryCode` | string |  |
| `Result.Provider` | string |  |
| `Result.TelephoneNumber` | string |  |
| `Result.ValidationLevel` | string |  |
| `Result.ValidationResult` | string |  |
| `Status.CreditsRemaining` | number |  |
| `Status.ErrorMessage` | string |  |
| `Status.Success` | boolean |  |

## Native endpoint

Through the native Data8 API, this operation is `POST /PhoneValidation/IsValid.json` (base URL `https://webservices.data-8.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-phone-number.md) for the provider-specific parameters and requirements.

