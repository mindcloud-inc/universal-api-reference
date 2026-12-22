# Conta Azul: Get Acquittance



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-acquittance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-acquittance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baixa_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-acquittance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baixa_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `baixa_id` | string | yes | Conta Azul acquittance identifier from the path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conta_financeira": {},
      "data_pagamento": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "observacao": "string",
      "valor_composicao": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conta_financeira` | object |  |
| `data_pagamento` | date |  |
| `id` | string |  |
| `observacao` | string |  |
| `valor_composicao` | number |  |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/financeiro/eventos-financeiros/parcelas/baixa/{baixa_id}` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-acquittance.md) for the provider-specific parameters and requirements.

