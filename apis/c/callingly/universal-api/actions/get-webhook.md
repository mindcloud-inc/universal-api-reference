# Callingly: Get Webhook

Retrieves a webhook from Callingly.

```
POST https://connect.mindcloud.co/v2/universal/apps/callingly/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Callingly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callingly/actions/get-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callingly/actions/get-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The Callingly webhook ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": 1,
      "call_lead_status": "string",
      "call_status": "string",
      "direction": "string",
      "event": "string",
      "field": "string",
      "filter": "string",
      "id": 1,
      "name": "Ava Chen",
      "number_id": 1,
      "target_url": "https://example.com",
      "team_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number |  |
| `call_lead_status` | string |  |
| `call_status` | string |  |
| `direction` | string |  |
| `event` | string |  |
| `field` | string |  |
| `filter` | string |  |
| `id` | number |  |
| `name` | string |  |
| `number_id` | number |  |
| `target_url` | string |  |
| `team_id` | number |  |

## Native endpoint

Through the native Callingly API, this operation is `GET /v1/webhooks/{{id}}` (base URL `https://api.callingly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

