# Brasil API: List NCM Codes

Retrieves NCM codes from Brasil API.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-ncm-codes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-ncm-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-ncm-codes/run', {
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
      "ano_ato": "string",
      "codigo": "string",
      "data_fim": "string",
      "data_inicio": "string",
      "descricao": "string",
      "numero_ato": "string",
      "tipo_ato": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ano_ato` | string |  |
| `codigo` | string |  |
| `data_fim` | string |  |
| `data_inicio` | string |  |
| `descricao` | string |  |
| `numero_ato` | string |  |
| `tipo_ato` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /ncm/v1` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ncm-codes.md) for the provider-specific parameters and requirements.

