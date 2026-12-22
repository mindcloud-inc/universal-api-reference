# Mercado Pago: Update Preference

Updates an existing checkout preference in Mercado Pago.

```
POST https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/update-preference/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mercado Pago `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/update-preference/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/update-preference/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `items[]` | array<object> | no |  |
| `items[].title` | string | no |  |
| `items[].quantity` | number | no |  |
| `items[].unit_price` | number | no |  |
| `items[].currency_id` | string | no |  |
| `payer` | object | no |  |
| `payer.email` | string | no |  |
| `payer.first_name` | string | no |  |
| `payer.last_name` | string | no |  |
| `payment_methods` | object | no |  |
| `payment_methods.installments` | number | no |  |
| `payment_methods.default_payment_method_id` | string | no |  |
| `payment_methods.default_installments` | number | no |  |
| `payment_methods.default_payment_type_id` | string | no |  |
| `payment_methods.excluded_payment_methods[]` | array<object> | no |  |
| `payment_methods.excluded_payment_methods[].id` | string | no |  |
| `payment_methods.excluded_payment_types[]` | array<object> | no |  |
| `payment_methods.excluded_payment_types[].id` | string | no |  |
| `back_urls` | object | no |  |
| `back_urls.success` | string | no |  |
| `back_urls.pending` | string | no |  |
| `back_urls.failure` | string | no |  |
| `notification_url` | string | no | Use an HTTPS callback URL. |
| `external_reference` | string | no |  |
| `auto_return` | string | no |  |
| `binary_mode` | boolean | no |  |
| `expires` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Mercado Pago API, this operation is `PUT /checkout/preferences/{id}` (base URL `https://api.mercadopago.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-preference.md) for the provider-specific parameters and requirements.

