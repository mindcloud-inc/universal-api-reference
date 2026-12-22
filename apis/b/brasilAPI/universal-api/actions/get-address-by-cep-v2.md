# Brasil API: Get Address by CEP V2

Retrieves an address and geolocation from Brasil API by CEP.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-address-by-cep-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-address-by-cep-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cep": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-address-by-cep-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cep": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cep` | string | yes | The CEP to look up, with or without hyphen. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cep": "string",
      "city": "string",
      "location": {},
      "neighborhood": "string",
      "state": "string",
      "street": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cep` | string |  |
| `city` | string |  |
| `location` | object |  |
| `neighborhood` | string |  |
| `state` | string |  |
| `street` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /cep/v2/{cep}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-address-by-cep-v2.md) for the provider-specific parameters and requirements.

