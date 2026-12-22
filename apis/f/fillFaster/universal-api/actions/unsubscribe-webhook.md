# FillFaster: Unsubscribe Webhook

Removes a webhook URL from a FillFaster form.

```
POST https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/unsubscribe-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FillFaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/unsubscribe-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/unsubscribe-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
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
| `formId` | string | yes | FillFaster form identifier. |
| `url` | string | yes | Webhook destination URL to remove. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string | Error message when the request fails. |
| `message` | string | Success message from FillFaster. |

## Native endpoint

Through the native FillFaster API, this operation is `POST /v1/form/:formId/webhook/unsubscribe` (base URL `https://api.fillfaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unsubscribe-webhook.md) for the provider-specific parameters and requirements.

