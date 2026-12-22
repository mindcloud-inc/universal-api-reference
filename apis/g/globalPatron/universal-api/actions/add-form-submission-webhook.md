# Global Patron: Add Form Submission Webhook

Adds a form submission webhook in Global Patron.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/add-form-submission-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Patron `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/add-form-submission-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "webhookUrl": "https://example.com",
    "webhookName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/add-form-submission-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "webhookUrl": "https://example.com",
      "webhookName": "Ava Chen"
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
| `webhookUrl` | string | yes | Destination URL that will receive submission webhook calls. |
| `webhookName` | string | yes | Human-readable webhook name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionSuccessful": true,
      "error": "string",
      "formId": "string",
      "id": "string",
      "message": "string",
      "webhookDestinationUrl": "https://example.com",
      "webhookName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionSuccessful` | boolean | Whether GlobalPatron reports the action was successful. |
| `error` | string | Provider error message when present. |
| `formId` | string | Form identifier. |
| `id` | string | Created webhook identifier. |
| `message` | string | Provider status message. |
| `webhookDestinationUrl` | string | Webhook destination URL. |
| `webhookName` | string | Webhook display name. |

## Native endpoint

Through the native Global Patron API, this operation is `POST /api/restricted/form/{formId}/submissionwebhook` (base URL `https://api.globalpatron.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-form-submission-webhook.md) for the provider-specific parameters and requirements.

