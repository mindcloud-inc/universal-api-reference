# API Labz: IBAN Validator

Validates an IBAN with API Labz.

```
POST https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/iban-validator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a API Labz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/iban-validator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iban": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/iban-validator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iban": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iban` | string | yes | IBAN to validate |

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
| `iban` | string |  |
| `isValid` | boolean |  |

## Native endpoint

Through the native API Labz API, this operation is `POST /module/113` (base URL `https://hub.apilabz.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/iban-validator.md) for the provider-specific parameters and requirements.

