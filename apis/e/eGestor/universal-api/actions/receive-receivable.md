# eGestor: Receive Receivable

Marks a receivable as received in eGestor.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/receive-receivable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eGestor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/receive-receivable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigo": 1,
    "valor": 1,
    "dtPgto": "string",
    "dtComp": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/receive-receivable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "codigo": 1,
      "valor": 1,
      "dtPgto": "string",
      "dtComp": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `codigo` | number | yes |  |
| `valor` | number | yes |  |
| `dtPgto` | string | yes |  |
| `dtComp` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "fields": "string",
      "msg": "string",
      "obs": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | HTTP-style success code returned by eGestor. |
| `fields` | string | Field-level details when present. |
| `msg` | string | Provider message describing the receivable receipt result. |
| `obs` | string | Additional provider notes when present. |

## Native endpoint

Through the native eGestor API, this operation is `PUT /recebimentos/:codigo/receber` (base URL `https://api.egestor.com.br/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/receive-receivable.md) for the provider-specific parameters and requirements.

