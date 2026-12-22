# Brasil API: List PIX Participants

Retrieves PIX participants from Brasil API.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-pix-participants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-pix-participants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-pix-participants/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "inicio_operacao": "string",
      "ispb": "string",
      "modalidade_participacao": "string",
      "nome": "string",
      "nome_reduzido": "string",
      "tipo_participacao": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inicio_operacao` | string |  |
| `ispb` | string |  |
| `modalidade_participacao` | string |  |
| `nome` | string |  |
| `nome_reduzido` | string |  |
| `tipo_participacao` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /pix/v1/participants` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pix-participants.md) for the provider-specific parameters and requirements.

