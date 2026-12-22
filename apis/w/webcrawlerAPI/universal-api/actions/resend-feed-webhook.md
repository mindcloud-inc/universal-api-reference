# Webcrawler API: Resend Feed Webhook

Resends a feed webhook from Webcrawler API.

```
POST https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/resend-feed-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webcrawler API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/resend-feed-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/resend-feed-webhook/run', {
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
| `id` | string | yes | Feed identifier returned by List Feeds or Create Feed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "feed_run_id": "string",
      "items_sent": 1,
      "message": "string",
      "webhook_status": 1,
      "webhook_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `feed_run_id` | string | Feed run identifier that the webhook was resent for. |
| `items_sent` | number | Number of feed items included in the resent webhook. |
| `message` | string | Provider resend status message. |
| `webhook_status` | number | HTTP status code returned by the webhook receiver. |
| `webhook_url` | string | Webhook URL that received the resend attempt. |

## Native endpoint

Through the native Webcrawler API API, this operation is `POST /v2/feed/:id/webhook/resend` (base URL `https://api.webcrawlerapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resend-feed-webhook.md) for the provider-specific parameters and requirements.

