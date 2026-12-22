# Conta Azul: Get Financial Installment



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-financial-installment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-financial-installment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-financial-installment/run', {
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
| `id` | string | yes | Conta Azul installment identifier from the path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data_vencimento": "2026-05-07T12:00:00.000Z",
      "evento": {},
      "id": "string",
      "referencia": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data_vencimento` | date |  |
| `evento` | object |  |
| `id` | string |  |
| `referencia` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/financeiro/eventos-financeiros/parcelas/{id}` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-financial-installment.md) for the provider-specific parameters and requirements.

