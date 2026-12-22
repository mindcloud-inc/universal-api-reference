# Conta Azul: Search Accounts Receivable



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/search-accounts-receivable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/search-accounts-receivable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data_vencimento_ate": "2026-05-07T12:00:00.000Z",
    "data_vencimento_de": "2026-05-07T12:00:00.000Z",
    "pagina": 1,
    "tamanho_pagina": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/search-accounts-receivable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data_vencimento_ate": "2026-05-07T12:00:00.000Z",
      "data_vencimento_de": "2026-05-07T12:00:00.000Z",
      "pagina": 1,
      "tamanho_pagina": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data_vencimento_ate` | date | yes | Required upper due-date bound. |
| `data_vencimento_de` | date | yes | Required lower due-date bound. |
| `pagina` | number | yes | Page number required by Conta Azul. |
| `tamanho_pagina` | number | yes | Page size required by Conta Azul. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "itens": [
        {}
      ],
      "itens_totais": 1,
      "totais": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itens` | array<object> |  |
| `itens_totais` | number |  |
| `totais` | object |  |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/financeiro/eventos-financeiros/contas-a-receber/buscar` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-accounts-receivable.md) for the provider-specific parameters and requirements.

