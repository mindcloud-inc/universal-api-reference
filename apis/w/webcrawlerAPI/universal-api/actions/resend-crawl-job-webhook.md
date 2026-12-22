# Webcrawler API: Resend Crawl Job Webhook

Resends a crawl job webhook from Webcrawler API.

```
POST https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/resend-crawl-job-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webcrawler API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/resend-crawl-job-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/resend-crawl-job-webhook/run', {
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
| `id` | string | yes | Completed crawl job identifier returned by Create Crawl Job or Get Crawl Job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "job_id": "string",
      "message": "string",
      "status_code": 1,
      "success": true,
      "webhook_error": "string",
      "webhook_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `job_id` | string | Crawl job identifier that the webhook was resent for. |
| `message` | string | Provider resend status message. |
| `status_code` | number | HTTP status code returned by the webhook receiver. |
| `success` | boolean | Whether the webhook resend succeeded. |
| `webhook_error` | string | Webhook delivery error returned by the provider when present. |
| `webhook_url` | string | Webhook URL that received the resend attempt. |

## Native endpoint

Through the native Webcrawler API API, this operation is `POST /v1/job/:id/webhook/resend` (base URL `https://api.webcrawlerapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resend-crawl-job-webhook.md) for the provider-specific parameters and requirements.

