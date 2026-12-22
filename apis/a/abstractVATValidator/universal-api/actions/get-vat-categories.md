# Abstract VAT Validator: Get VAT Categories

Retrieves VAT rate categories for a country from Abstract VAT Validator.

```
POST https://connect.mindcloud.co/v2/universal/apps/abstractVATValidator/actions/get-vat-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Abstract VAT Validator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractVATValidator/actions/get-vat-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country_code": "DE"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abstractVATValidator/actions/get-vat-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country_code": "DE"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country_code` | string | yes | Two-letter ISO 3166-1 alpha-2 country code to retrieve VAT categories for. Example: `DE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "country_code": "string",
      "description": "string",
      "rate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | VAT category name. |
| `country_code` | string | Two-letter country code for the VAT category. |
| `description` | string | Description of the VAT category. |
| `rate` | string | VAT rate for the category. |

## Native endpoint

Through the native Abstract VAT Validator API, this operation is `GET /categories` (base URL `https://vat.abstractapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vat-categories.md) for the provider-specific parameters and requirements.

