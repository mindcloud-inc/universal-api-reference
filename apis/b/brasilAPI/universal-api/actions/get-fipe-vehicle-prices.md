# Brasil API: Get FIPE Vehicle Prices

Retrieves FIPE vehicle prices from Brasil API by FIPE code.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-fipe-vehicle-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-fipe-vehicle-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigoFipe": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-fipe-vehicle-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "codigoFipe": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codigoFipe` | string | yes | The FIPE code to price. |
| `tabelaReferencia` | string | no | Optional FIPE reference table code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "anoModelo": 1,
      "codigoFipe": "string",
      "combustivel": "string",
      "dataConsulta": "string",
      "marca": "string",
      "mesReferencia": "string",
      "modelo": "string",
      "siglaCombustivel": "string",
      "tipoVeiculo": 1,
      "valor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `anoModelo` | number |  |
| `codigoFipe` | string |  |
| `combustivel` | string |  |
| `dataConsulta` | string |  |
| `marca` | string |  |
| `mesReferencia` | string |  |
| `modelo` | string |  |
| `siglaCombustivel` | string |  |
| `tipoVeiculo` | number |  |
| `valor` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /fipe/preco/v1/{codigoFipe}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fipe-vehicle-prices.md) for the provider-specific parameters and requirements.

