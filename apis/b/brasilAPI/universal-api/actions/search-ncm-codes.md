# Brasil API: Search NCM Codes

Finds NCM codes in Brasil API by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/search-ncm-codes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/search-ncm-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "search": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/search-ncm-codes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "search": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | yes | The NCM code or description search term. |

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

Through the native Brasil API API, this operation is `GET /ncm/v1` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-ncm-codes.md) for the provider-specific parameters and requirements.

