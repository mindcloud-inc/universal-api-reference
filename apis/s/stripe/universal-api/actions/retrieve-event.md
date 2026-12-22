# Stripe: Retrieve Event



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event": "evt_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event": "evt_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | string | yes | Example: `evt_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiVersion": "string",
      "created": 1,
      "data": {},
      "id": "string",
      "livemode": true,
      "pendingWebhooks": 1,
      "request": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiVersion` | string |  |
| `created` | number |  |
| `data` | object |  |
| `id` | string |  |
| `livemode` | boolean |  |
| `pendingWebhooks` | number |  |
| `request` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET events/:event` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-event.md) for the provider-specific parameters and requirements.

