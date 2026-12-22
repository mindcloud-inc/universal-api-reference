# eGestor: Get Receivable

Retrieves details for a receivable from eGestor.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-receivable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGestor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-receivable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigo": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/get-receivable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "codigo": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codigo` | number | yes | Internal receivable code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "codContato": 1,
      "codDisponivel": 1,
      "codFormaPgto": 1,
      "codigo": 1,
      "codModulo": 1,
      "codPlanoContas": 1,
      "descricao": "string",
      "dtCad": "2026-05-07T12:00:00.000Z",
      "dtComp": "2026-05-07T12:00:00.000Z",
      "dtCred": "2026-05-07T12:00:00.000Z",
      "dtPgto": "2026-05-07T12:00:00.000Z",
      "dtVenc": "2026-05-07T12:00:00.000Z",
      "numDoc": "string",
      "obs": "string",
      "origem": "string",
      "situacao": 1,
      "taxa": 1,
      "valor": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `codContato` | number |  |
| `codDisponivel` | number |  |
| `codFormaPgto` | number |  |
| `codigo` | number |  |
| `codModulo` | number |  |
| `codPlanoContas` | number |  |
| `descricao` | string |  |
| `dtCad` | date |  |
| `dtComp` | date |  |
| `dtCred` | date |  |
| `dtPgto` | date |  |
| `dtVenc` | date |  |
| `numDoc` | string |  |
| `obs` | string |  |
| `origem` | string |  |
| `situacao` | number |  |
| `taxa` | number |  |
| `valor` | number |  |

## Native endpoint

Through the native eGestor API, this operation is `GET /recebimentos/:codigo` (base URL `https://api.egestor.com.br/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-receivable.md) for the provider-specific parameters and requirements.

