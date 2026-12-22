# Brasil API: Get DDD Info

Retrieves DDD cities and state information from Brasil API.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-ddd-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-ddd-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ddd": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-ddd-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ddd": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ddd` | string | yes | The Brazilian telephone area code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cities": [
        "string"
      ],
      "nome": "string",
      "regiao": {},
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cities` | array<string> |  |
| `nome` | string |  |
| `regiao` | object |  |
| `state` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /ddd/v1/{ddd}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ddd-info.md) for the provider-specific parameters and requirements.

