# Mercado Pago: Search Preferences

Finds checkout preferences in Mercado Pago by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-preferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mercado Pago `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-preferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mercadoPago/actions/search-preferences/run', {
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
| `sponsor_id` | number | no |  |
| `external_reference` | string | no |  |
| `site_id` | string | no |  |
| `marketplace` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "elements": [
        [
          {}
        ]
      ],
      "next_offset": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `elements[]` | array<object> |  |
| `next_offset` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Mercado Pago API, this operation is `GET /checkout/preferences/search` (base URL `https://api.mercadopago.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-preferences.md) for the provider-specific parameters and requirements.

