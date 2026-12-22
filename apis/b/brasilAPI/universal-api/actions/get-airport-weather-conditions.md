# Brasil API: Get Airport Weather Conditions

Retrieves current airport weather conditions from Brasil API by ICAO code.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-airport-weather-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-airport-weather-conditions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "icaoCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-airport-weather-conditions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "icaoCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `icaoCode` | string | yes | The 4-letter ICAO airport code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "atualizado_em": "string",
      "codigo_icao": "string",
      "condicao": "string",
      "condicao_desc": "string",
      "direcao_vento": 1,
      "pressao_atmosferica": 1,
      "temp": 1,
      "umidade": 1,
      "vento": 1,
      "visibilidade": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `atualizado_em` | string |  |
| `codigo_icao` | string |  |
| `condicao` | string |  |
| `condicao_desc` | string |  |
| `direcao_vento` | number |  |
| `pressao_atmosferica` | number |  |
| `temp` | number |  |
| `umidade` | number |  |
| `vento` | number |  |
| `visibilidade` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /cptec/v1/clima/aeroporto/{icaoCode}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-airport-weather-conditions.md) for the provider-specific parameters and requirements.

