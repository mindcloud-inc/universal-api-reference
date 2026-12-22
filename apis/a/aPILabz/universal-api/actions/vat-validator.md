# API Labz: VAT Validator

Validates a VAT number with API Labz.

```
POST https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/vat-validator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a API Labz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/vat-validator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vatNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/vat-validator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vatNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vatNumber` | string | yes | VAT number to validate |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {
        "address": "string",
        "name": "Ava Chen"
      },
      "country": {
        "code": "string",
        "name": "Ava Chen"
      },
      "valid": true,
      "vatNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company.address` | string |  |
| `company.name` | string |  |
| `country.code` | string |  |
| `country.name` | string |  |
| `valid` | boolean |  |
| `vatNumber` | string |  |

## Native endpoint

Through the native API Labz API, this operation is `POST /module/114` (base URL `https://hub.apilabz.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/vat-validator.md) for the provider-specific parameters and requirements.

