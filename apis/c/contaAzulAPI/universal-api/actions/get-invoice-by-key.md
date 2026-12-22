# Conta Azul: Get Invoice By Key



```
POST https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-invoice-by-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conta Azul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-invoice-by-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chave": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-invoice-by-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chave": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chave` | string | yes | Conta Azul invoice key from the path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chave": "string",
      "data_emissao": "2026-05-07T12:00:00.000Z",
      "numero": "string",
      "situacao": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chave` | string |  |
| `data_emissao` | date |  |
| `numero` | string |  |
| `situacao` | string |  |

## Native endpoint

Through the native Conta Azul API, this operation is `GET /v1/notas-fiscais/{chave}` (base URL `https://api-v2.contaazul.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice-by-key.md) for the provider-specific parameters and requirements.

