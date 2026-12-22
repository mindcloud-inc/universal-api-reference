# Global Patron: List Form Submission Webhooks

Lists form submission webhooks in Global Patron.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/list-form-submission-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Patron `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/list-form-submission-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/list-form-submission-webhooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | ID of the form. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formId": "string",
      "httpHeaderKey": "string",
      "httpHeaderValue": "string",
      "id": "string",
      "webhookDestinationUrl": "https://example.com",
      "webhookName": "Ava Chen",
      "webhookSharedSecret": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formId` | string | Form identifier. |
| `httpHeaderKey` | string | Optional custom header key. |
| `httpHeaderValue` | string | Optional custom header value. |
| `id` | string | Webhook identifier. |
| `webhookDestinationUrl` | string | Webhook destination URL. |
| `webhookName` | string | Webhook display name. |
| `webhookSharedSecret` | string | Optional webhook shared secret. |

## Native endpoint

Through the native Global Patron API, this operation is `GET /api/restricted/form/{formId}/submissionwebhook` (base URL `https://api.globalpatron.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-submission-webhooks.md) for the provider-specific parameters and requirements.

