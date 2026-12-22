# eGestor: Update Payable

Updates an existing payable in eGestor.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/update-payable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGestor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/update-payable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigo": 1,
    "codPlanoContas": 1,
    "descricao": "string",
    "codDisponivel": 1,
    "valor": 1,
    "dtComp": "string",
    "dtVenc": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/update-payable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "codigo": 1,
      "codPlanoContas": 1,
      "descricao": "string",
      "codDisponivel": 1,
      "valor": 1,
      "dtComp": "string",
      "dtVenc": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codigo` | number | yes |  |
| `codPlanoContas` | number | yes |  |
| `numDoc` | string | no |  |
| `descricao` | string | yes |  |
| `codDisponivel` | number | yes |  |
| `valor` | number | yes |  |
| `dtComp` | string | yes |  |
| `dtVenc` | string | yes |  |
| `obs` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codFormaPgto` | number | no |  |
| `codContato` | number | no |  |
| `tags` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "codigo": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `codigo` | number |  |

## Native endpoint

Through the native eGestor API, this operation is `PUT /pagamentos/:codigo` (base URL `https://api.egestor.com.br/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-payable.md) for the provider-specific parameters and requirements.

