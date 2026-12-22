# Mercado Pago: Search Payments

Finds payments in Mercado Pago by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-payments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mercado Pago `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sort": "date_created",
    "criteria": "desc",
    "external_reference": "string",
    "range": "date_created"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-payments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sort": "date_created",
      "criteria": "desc",
      "external_reference": "string",
      "range": "date_created"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort` | string | yes | Default: `date_created`. |
| `criteria` | string | yes | Default: `desc`. |
| `external_reference` | string | yes |  |
| `range` | string | yes | Default: `date_created`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `begin_date` | string | no |  |
| `end_date` | string | no |  |
| `store_id` | number | no |  |
| `pos_id` | number | no |  |
| `collector.id` | number | no |  |
| `payer.id` | number | no |  |
| `installments` | number | no |  |
| `payment_method_id` | string | no |  |
| `payment_type_id` | string | no |  |
| `operation_type` | string | no |  |
| `processing_mode` | string | no |  |
| `status` | string | no |  |
| `status_detail` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paging": {
        "limit": 1,
        "offset": 1,
        "total": 1
      },
      "results": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paging.limit` | number |  |
| `paging.offset` | number |  |
| `paging.total` | number |  |
| `results[]` | array<object> |  |

## Native endpoint

Through the native Mercado Pago API, this operation is `GET /v1/payments/search` (base URL `https://api.mercadopago.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-payments.md) for the provider-specific parameters and requirements.

