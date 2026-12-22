# Order Sender: List Prospects

Retrieves prospect records from Order Sender.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/list-prospects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Order Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/list-prospects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderSender/actions/list-prospects/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "citta": "string",
      "codice": "string",
      "email": "ava@example.com",
      "nome": "string",
      "ragione_sociale": "string",
      "telefono": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `citta` | string |  |
| `codice` | string |  |
| `email` | string |  |
| `nome` | string |  |
| `ragione_sociale` | string |  |
| `telefono` | string |  |

## Native endpoint

Through the native Order Sender API, this operation is `GET /op/export/res/prospect` (base URL `https://business.ordersender.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-prospects.md) for the provider-specific parameters and requirements.

