# WebChange Detector: Create Webhook

Creates a new webhook in WebChange Detector.

```
POST https://connect.mindcloud.co/v2/universal/apps/webChangeDetector/actions/create-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebChange Detector `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webChangeDetector/actions/create-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event": "batch_finished",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webChangeDetector/actions/create-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event": "batch_finished",
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | list | yes | One of: `batch_finished`, `comparison_status_new`, `comparison_status_new_collection`, `comparison_summary`, `queue_status_done`, `queue_status_failed`, `wordpress_cron`, `wordpress_single_call`. |
| `url` | string | yes |  |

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

Through the native WebChange Detector API, this operation is `POST /api/v2/webhooks` (base URL `https://api.webchangedetector.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-webhook.md) for the provider-specific parameters and requirements.

