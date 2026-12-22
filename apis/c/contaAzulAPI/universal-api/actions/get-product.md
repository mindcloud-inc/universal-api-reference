# Conta Azul: Get Product



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-product/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-product/run', {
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
| `id` | string | yes | Conta Azul product identifier from the path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversao_unidade_medida": [
        {}
      ],
      "descricao": "string",
      "estoque": {},
      "fiscal": {},
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversao_unidade_medida` | array<object> |  |
| `descricao` | string |  |
| `estoque` | object |  |
| `fiscal` | object |  |
| `id` | string |  |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/produtos/{id}` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

