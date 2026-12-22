# Brasil API: Get Brokerage by CNPJ

Retrieves a brokerage from Brasil API by CNPJ.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-brokerage-by-cnpj/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-brokerage-by-cnpj/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cnpj": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-brokerage-by-cnpj/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cnpj": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cnpj` | string | yes | The brokerage CNPJ identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cnpj": "string",
      "codigo_cvm": "string",
      "email": "ava@example.com",
      "municipio": "string",
      "nome_comercial": "string",
      "nome_social": "string",
      "telefone": "string",
      "uf": "string",
      "valor_patrimonio_liquido": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cnpj` | string |  |
| `codigo_cvm` | string |  |
| `email` | string |  |
| `municipio` | string |  |
| `nome_comercial` | string |  |
| `nome_social` | string |  |
| `telefone` | string |  |
| `uf` | string |  |
| `valor_patrimonio_liquido` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /cvm/corretoras/v1/{cnpj}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-brokerage-by-cnpj.md) for the provider-specific parameters and requirements.

