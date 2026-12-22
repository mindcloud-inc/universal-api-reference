# Conta Azul: List Service Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/list-service-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/list-service-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data_competencia_ate": "2026-05-07T12:00:00.000Z",
    "data_competencia_de": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/list-service-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data_competencia_ate": "2026-05-07T12:00:00.000Z",
      "data_competencia_de": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data_competencia_ate` | date | yes | Required competence end date. |
| `data_competencia_de` | date | yes | Required competence start date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "itens": [
        {}
      ],
      "paginacao": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itens` | array<object> |  |
| `paginacao` | object |  |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/notas-fiscais-servico` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-service-invoices.md) for the provider-specific parameters and requirements.

