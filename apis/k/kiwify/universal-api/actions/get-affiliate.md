# Kiwify: Get Affiliate

Retrieves an affiliate from Kiwify.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-affiliate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-affiliate/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-affiliate/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliate_id": "string",
      "commission": 1,
      "company_cnpj": "string",
      "company_name": "Ava Chen",
      "created_at": "string",
      "director_cpf": "string",
      "email": "ava@example.com",
      "name": "Ava Chen",
      "product": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate_id` | string |  |
| `commission` | number |  |
| `company_cnpj` | string |  |
| `company_name` | string |  |
| `created_at` | string |  |
| `director_cpf` | string |  |
| `email` | string |  |
| `name` | string |  |
| `product` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Kiwify API, this operation is `GET /v1/affiliates/:id` (base URL `https://public-api.kiwify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-affiliate.md) for the provider-specific parameters and requirements.

