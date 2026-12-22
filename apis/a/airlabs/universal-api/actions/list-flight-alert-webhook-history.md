# Airlabs: List Flight Alert Webhook History

Retrieves flight alert webhook history from Airlabs.

```
POST https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/list-flight-alert-webhook-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airlabs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/list-flight-alert-webhook-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/list-flight-alert-webhook-history/run', {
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
| `days` | number | no | Number of days of webhook history to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listenerId` | number | no | Filter webhook history by listener ID when needed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changed": [
        "string"
      ],
      "created": "string",
      "flight": {},
      "listener_id": 1,
      "performed": "string",
      "res_headers": {},
      "res_status": 1,
      "webhook_id": 1,
      "webhook_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changed` | array<string> | Changed flight fields. |
| `created` | string | Webhook creation date. |
| `flight` | object | Flight payload sent to the webhook. |
| `listener_id` | number | AirLabs listener ID. |
| `performed` | string | Webhook performed date. |
| `res_headers` | object | Webhook response headers. |
| `res_status` | number | Webhook response status. |
| `webhook_id` | number | Webhook delivery ID. |
| `webhook_url` | string | Webhook destination URL. |

## Native endpoint

Through the native Airlabs API, this operation is `GET /webhooks` (base URL `https://airlabs.co/api/v9`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-flight-alert-webhook-history.md) for the provider-specific parameters and requirements.

