# eGestor: List Purchases

Retrieves a list of purchases from eGestor.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/list-purchases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGestor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/list-purchases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/list-purchases/run', {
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
| `filtro` | string | no | Busca a string informada nos campos código da compra, palavras-chave e nome do fornecedor. Example: `MindCloud Purchase Supplier 20260401`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "data": [
        {
          "ativo": 1,
          "codContato": 1,
          "codigo": 1,
          "dtCompra": "2026-05-07T12:00:00.000Z",
          "dtEntrega": "2026-05-07T12:00:00.000Z",
          "nomeContato": "string",
          "numNota": "string",
          "obs": "string",
          "situacao": 1,
          "valorTotal": 1
        }
      ],
      "from": 1,
      "lastPage": 1,
      "nextPageUrl": {},
      "perPage": 1,
      "prevPageUrl": {},
      "to": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `data[].ativo` | number |  |
| `data[].codContato` | number |  |
| `data[].codigo` | number |  |
| `data[].dtCompra` | date |  |
| `data[].dtEntrega` | date |  |
| `data[].nomeContato` | string |  |
| `data[].numNota` | string |  |
| `data[].obs` | string |  |
| `data[].situacao` | number |  |
| `data[].valorTotal` | number |  |
| `from` | number |  |
| `lastPage` | number |  |
| `nextPageUrl` | object |  |
| `perPage` | number |  |
| `prevPageUrl` | object |  |
| `to` | number |  |
| `total` | number |  |

## Native endpoint

Through the native eGestor API, this operation is `GET /compras` (base URL `https://api.egestor.com.br/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-purchases.md) for the provider-specific parameters and requirements.

