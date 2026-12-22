# Brasil API: Get Company by CNPJ

Retrieves company details from Brasil API by CNPJ.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-company-by-cnpj/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-company-by-cnpj/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-company-by-cnpj/run', {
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
| `cnpj` | string | yes | The 14-digit CNPJ identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bairro": "string",
      "capital_social": 1,
      "cep": 1,
      "cnaes_secundarios": [
        {}
      ],
      "cnpj": "string",
      "complemento": "string",
      "descricao_situacao_cadastral": "string",
      "email": "ava@example.com",
      "logradouro": "string",
      "municipio": "string",
      "nome_fantasia": "string",
      "numero": "string",
      "qsa": [
        {}
      ],
      "razao_social": "string",
      "regime_tributario": [
        {}
      ],
      "situacao_cadastral": 1,
      "uf": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bairro` | string |  |
| `capital_social` | number |  |
| `cep` | number |  |
| `cnaes_secundarios` | array<object> |  |
| `cnpj` | string |  |
| `complemento` | string |  |
| `descricao_situacao_cadastral` | string |  |
| `email` | string |  |
| `logradouro` | string |  |
| `municipio` | string |  |
| `nome_fantasia` | string |  |
| `numero` | string |  |
| `qsa` | array<object> |  |
| `razao_social` | string |  |
| `regime_tributario` | array<object> |  |
| `situacao_cadastral` | number |  |
| `uf` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /cnpj/v1/{cnpj}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-by-cnpj.md) for the provider-specific parameters and requirements.

