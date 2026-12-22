# Typeform: Retrieve Single Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-single-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-single-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "tag": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-single-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "tag": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | Typeform form identifier. |
| `tag` | string | yes | Webhook tag. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "enabled": true,
      "eventTypes": {
        "formResponse": true
      },
      "formId": "string",
      "id": "string",
      "secret": "string",
      "tag": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "verifySsl": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `enabled` | boolean | Whether webhook is enabled. |
| `eventTypes` | object | Webhook event type configuration. |
| `eventTypes.formResponse` | boolean | Whether form_response events are enabled. |
| `formId` | string | Form ID. |
| `id` | string | Webhook ID. |
| `secret` | string | Webhook secret. |
| `tag` | string | Webhook tag. |
| `updatedAt` | date | Last update timestamp. |
| `url` | string | Webhook destination URL. |
| `verifySsl` | boolean | Whether SSL verification is enabled. |

## Native endpoint

Through the native Typeform API, this operation is `GET /forms/:formId/webhooks/:tag` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-single-webhook.md) for the provider-specific parameters and requirements.

