# Buttondown: Retrieve Webhook

Retrieves a webhook from Buttondown.

```
POST https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/retrieve-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buttondown `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/retrieve-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/retrieve-webhook/run', {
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
| `id` | string | yes | Webhook ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "eventTypes": [
        "string"
      ],
      "id": "string",
      "signingKey": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date | When the webhook was created in Buttondown. |
| `description` | string | Optional descriptive label stored on the webhook. |
| `eventTypes` | array<string> | Exact Buttondown event types configured for this webhook. |
| `id` | string | Buttondown webhook ID. |
| `signingKey` | string | Webhook signing key when Buttondown returns it. |
| `status` | string | Current webhook status. |
| `url` | string | Destination URL for webhook deliveries. |

## Native endpoint

Through the native Buttondown API, this operation is `GET /webhooks/:id` (base URL `https://api.buttondown.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-webhook.md) for the provider-specific parameters and requirements.

