# Brasil API: List FIPE Vehicles

Retrieves FIPE vehicles from Brasil API by brand and vehicle type.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-fipe-vehicles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-fipe-vehicles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tipoVeiculo": "string",
    "codigoMarca": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/list-fipe-vehicles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tipoVeiculo": "string",
      "codigoMarca": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tipoVeiculo` | string | yes | The FIPE vehicle type. |
| `codigoMarca` | string | yes | The FIPE brand code. |
| `tabelaReferencia` | string | no | Optional FIPE reference table code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "modelo": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `modelo` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /fipe/veiculos/v1/{tipoVeiculo}/{codigoMarca}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fipe-vehicles.md) for the provider-specific parameters and requirements.

