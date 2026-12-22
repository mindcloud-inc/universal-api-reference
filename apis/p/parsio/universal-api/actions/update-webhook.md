# Parsio: Update Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/parsio/actions/update-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parsio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parsio/actions/update-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parsio/actions/update-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookId` | string | yes | Webhook ID. |
| `url` | string | no | Destination webhook URL. |
| `event` | string | no | Trigger event. |
| `enabled` | boolean | no | Whether the webhook is enabled. |
| `tableId` | string | no | Table ID for table.parsed events. Default: `default`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errFields": {},
      "errMsg": "string",
      "isError": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errFields` | object | Provider error field details. |
| `errMsg` | string | Provider error message. |
| `isError` | boolean | Whether the update failed. |

## Native endpoint

Through the native Parsio API, this operation is `POST /webhooks` (base URL `https://api.parsio.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook.md) for the provider-specific parameters and requirements.

