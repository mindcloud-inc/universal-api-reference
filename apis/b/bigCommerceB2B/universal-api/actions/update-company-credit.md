# BigCommerce (B2B): Update Company Credit



```
POST https://connect.mindcloud.co/v2/universal/apps/bigCommerceB2B/actions/update-company-credit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigCommerce (B2B) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigCommerceB2B/actions/update-company-credit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigCommerceB2B/actions/update-company-credit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `availableCredit` | number | no |  |
| `creditCurrency` | string | no |  |
| `creditHold` | boolean | no |  |
| `limitPurchases` | boolean | no |  |
| `companyId` | string | yes |  |
| `creditEnabled` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "availableCredit": {},
        "creditCurrency": "string",
        "creditEnabled": true,
        "creditHold": true,
        "limitPurchases": true
      },
      "meta": {
        "message": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data.availableCredit` | object |  |
| `data.creditCurrency` | string |  |
| `data.creditEnabled` | boolean |  |
| `data.creditHold` | boolean |  |
| `data.limitPurchases` | boolean |  |
| `meta.message` | string |  |

## Native endpoint

Through the native BigCommerce (B2B) API, this operation is `PUT companies/:companyId/credit` (base URL `https://api-b2b.bigcommerce.com/api/v3/io/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-company-credit.md) for the provider-specific parameters and requirements.

