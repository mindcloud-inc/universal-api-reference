# Abstract IBAN Validator: Validate IBAN



```
POST https://connect.mindcloud.co/v2/universal/apps/abstractIBANValidator/actions/validate-iban/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Abstract IBAN Validator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractIBANValidator/actions/validate-iban/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iban": "BE71096123456769"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abstractIBANValidator/actions/validate-iban/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iban": "BE71096123456769"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iban` | string | yes | International Bank Account Number to validate. Abstract accepts whitespace in the IBAN value. Default: `BE71096123456769`. Example: `BE71096123456769`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "iban": "string",
      "isValid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `iban` | string | The IBAN submitted for validation. |
| `isValid` | boolean | Whether Abstract determined the submitted IBAN is valid. |

## Native endpoint

Through the native Abstract IBAN Validator API, this operation is `GET /v1/` (base URL `https://ibanvalidation.abstractapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-iban.md) for the provider-specific parameters and requirements.

