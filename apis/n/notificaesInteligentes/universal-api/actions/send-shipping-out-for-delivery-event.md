# Notificações Inteligentes: Send Shipping Out For Delivery Event

Creates a shipping out-for-delivery event in Notificações Inteligentes.

```
POST https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/send-shipping-out-for-delivery-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notificações Inteligentes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/send-shipping-out-for-delivery-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "store": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/send-shipping-out-for-delivery-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "store": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `store` | string | yes | The integration store identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native Notificações Inteligentes API, this operation is `POST /integrations/:store/events/shipping-out-for-delivery` (base URL `https://api.notificacoesinteligentes.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-shipping-out-for-delivery-event.md) for the provider-specific parameters and requirements.

