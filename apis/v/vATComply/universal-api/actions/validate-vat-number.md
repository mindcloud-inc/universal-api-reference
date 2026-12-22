# VAT Comply: Validate VAT Number

Validates a VAT number in VAT Comply.

```
POST https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/validate-vat-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VAT Comply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/validate-vat-number/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/validate-vat-number/run', {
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
| `vatNumber` | string | yes | The VAT number to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "country_code": "string",
      "name": "Ava Chen",
      "valid": true,
      "vat_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `country_code` | string |  |
| `name` | string |  |
| `valid` | boolean |  |
| `vat_number` | string |  |

## Native endpoint

Through the native VAT Comply API, this operation is `GET /vat` (base URL `https://api.vatcomply.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-vat-number.md) for the provider-specific parameters and requirements.

