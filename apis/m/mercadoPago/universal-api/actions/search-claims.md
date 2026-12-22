# Mercado Pago: Search Claims

Finds claims in Mercado Pago by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-claims/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mercado Pago `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-claims/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-claims/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | no |  |
| `type` | string | no |  |
| `stage` | string | no |  |
| `status` | string | no |  |
| `resource` | string | no |  |
| `resource_id` | number | no |  |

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

Through the native Mercado Pago API, this operation is `GET /post-purchase/v1/claims/search` (base URL `https://api.mercadopago.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-claims.md) for the provider-specific parameters and requirements.

