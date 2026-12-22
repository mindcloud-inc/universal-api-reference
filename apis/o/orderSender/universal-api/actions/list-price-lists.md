# Order Sender: List Price Lists

Retrieves price lists from Order Sender.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/list-price-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Order Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/list-price-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/list-price-lists/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `delimiter` | string | no | Delimiter used only when requesting CSV output. |
| `format` | string | no | Response format. Use json for structured records. |
| `fornitore` | string | no | Optional supplier code filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "codice": "string",
      "codice_fornitore": "string",
      "codice_prodotto": "string",
      "nome": "string",
      "prezzo": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `codice` | string |  |
| `codice_fornitore` | string |  |
| `codice_prodotto` | string |  |
| `nome` | string |  |
| `prezzo` | number |  |

## Native endpoint

Through the native Order Sender API, this operation is `GET /op/export/res/listini` (base URL `https://business.ordersender.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-price-lists.md) for the provider-specific parameters and requirements.

