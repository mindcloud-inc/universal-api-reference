# eGestor: Get Service

Retrieves details for a service from eGestor.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGestor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigo": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "codigo": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codigo` | number | yes | Código do serviço. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anotacoesInternas": "string",
      "cnae": "string",
      "codigo": 1,
      "codigoGrupoTributos": 1,
      "codTributacaoMun": "string",
      "descricao": "string",
      "dtCad": "2026-05-07T12:00:00.000Z",
      "itemListaServico": "string",
      "precoVenda": 1,
      "tags": [
        "string"
      ],
      "tipoProduto": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anotacoesInternas` | string |  |
| `cnae` | string |  |
| `codigo` | number |  |
| `codigoGrupoTributos` | number |  |
| `codTributacaoMun` | string |  |
| `descricao` | string |  |
| `dtCad` | date |  |
| `itemListaServico` | string |  |
| `precoVenda` | number |  |
| `tags[]` | string |  |
| `tipoProduto` | string |  |

## Native endpoint

Through the native eGestor API, this operation is `GET /servicos/:codigo` (base URL `https://api.egestor.com.br/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service.md) for the provider-specific parameters and requirements.

