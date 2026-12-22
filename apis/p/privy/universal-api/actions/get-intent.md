# Privy: Get Intent

Retrieves an intent from Privy by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-intent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-intent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "intentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-intent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "intentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `intentId` | string | yes | Privy intent ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action_result": {},
      "current_resource_data": {
        "address": "string",
        "id": "string"
      },
      "intent_type": "string",
      "request_details": {
        "body": {
          "wallet_id": "string"
        },
        "method": "string",
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action_result` | object |  |
| `current_resource_data.address` | string |  |
| `current_resource_data.id` | string |  |
| `intent_type` | string |  |
| `request_details.body.wallet_id` | string |  |
| `request_details.method` | string |  |
| `request_details.url` | string |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/intents/{{intentId}}` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-intent.md) for the provider-specific parameters and requirements.

