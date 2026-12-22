# Launch27: Get Billing Setup Intent

Retrieves a billing setup intent from Launch27.

```
POST https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-billing-setup-intent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch27 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-billing-setup-intent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-billing-setup-intent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Customer email used to request a billing setup intent. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "stripe_setup_intent_secret": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `stripe_setup_intent_secret` | string | Stripe setup intent secret returned for client-side card setup. |

## Native endpoint

Through the native Launch27 API, this operation is `POST setup/billing/setup_intent` (base URL `https://{{credentials.subdomain}}.launch27.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billing-setup-intent.md) for the provider-specific parameters and requirements.

