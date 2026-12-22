# Brasil API: Get City Weather Forecast by Days

Retrieves a city weather forecast from Brasil API for up to six days.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-city-weather-forecast-by-days/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-city-weather-forecast-by-days/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cityCode": "string",
    "days": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-city-weather-forecast-by-days/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cityCode": "string",
      "days": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cityCode` | string | yes | The CPTEC city code. |
| `days` | string | yes | The number of forecast days to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "atualizado_em": "string",
      "cidade": "string",
      "clima": [
        {}
      ],
      "estado": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `atualizado_em` | string |  |
| `cidade` | string |  |
| `clima` | array<object> |  |
| `estado` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /cptec/v1/clima/previsao/{cityCode}/{days}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-city-weather-forecast-by-days.md) for the provider-specific parameters and requirements.

