# Goody: Delete Webhook

Deletes a webhook endpoint from Goody.

```
POST https://connect.mindcloud.co/v2/universal/apps/goody/actions/delete-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goody `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goody/actions/delete-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goody/actions/delete-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Webhook endpoint ID |
| `url` | string | no | The URL for the webhook to call. |
| `events[]` | array<string> | no | Filter the events you want to get webhooks for. Refer to the Webhooks list for the event names. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Goody API returns.

## Native endpoint

Through the native Goody API, this operation is `DELETE /v1/webhooks/:id` (base URL `https://api.ongoody.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-webhook.md) for the provider-specific parameters and requirements.

