# ValidaCFDI: Validate CFDI by UUID

Validates a CFDI by UUID in ValidaCFDI.

```
POST https://connect.mindcloud.co/v2/universal/apps/validaCFDI/actions/validate-cfdi-by-uuid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ValidaCFDI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/validaCFDI/actions/validate-cfdi-by-uuid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string",
    "rfcEmisor": "string",
    "rfcReceptor": "string",
    "total": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/validaCFDI/actions/validate-cfdi-by-uuid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string",
      "rfcEmisor": "string",
      "rfcReceptor": "string",
      "total": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | CFDI UUID to validate. |
| `rfcEmisor` | string | yes | RFC of the CFDI issuer. |
| `rfcReceptor` | string | yes | RFC of the CFDI receiver. |
| `total` | number | yes | Total invoice amount for validation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cfdiData": {
        "codigoEstatus": "string",
        "esCancelable": "string",
        "estadoCancelacion": "string",
        "estadoCfdi": "string",
        "rfcEmisor": "string",
        "rfcReceptor": "string",
        "total": 1,
        "uuid": "string"
      },
      "errors": [
        "string"
      ],
      "status": "string",
      "valid": true,
      "validationTimestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cfdiData` | object | Structured CFDI validation details. |
| `cfdiData.codigoEstatus` | string | Provider status code and message. |
| `cfdiData.esCancelable` | string | Whether the CFDI can be cancelled. |
| `cfdiData.estadoCancelacion` | string | Cancellation status when available. |
| `cfdiData.estadoCfdi` | string | SAT CFDI status. |
| `cfdiData.rfcEmisor` | string | RFC of the invoice issuer from successful validation payloads. |
| `cfdiData.rfcReceptor` | string | RFC of the invoice receiver from successful validation payloads. |
| `cfdiData.total` | number | Invoice total from successful validation payloads. |
| `cfdiData.uuid` | string | CFDI UUID that was validated. |
| `errors` | array<string> | Validation errors when the CFDI could not be confirmed. |
| `status` | string | Validation status returned by the provider. |
| `valid` | boolean | Whether the CFDI validation succeeded. |
| `validationTimestamp` | date | Timestamp of the validation result. |

## Native endpoint

Through the native ValidaCFDI API, this operation is `POST /validate` (base URL `https://api.valida-cfdi.com.mx/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-cfdi-by-uuid.md) for the provider-specific parameters and requirements.

