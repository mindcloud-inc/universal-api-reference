# Buttondown: Send Draft Email

Sends a draft email from Buttondown to specific recipients.

```
POST https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/send-draft-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buttondown `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/send-draft-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "recipients[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/send-draft-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "recipients[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Email ID. |
| `recipients[]` | array<string> | yes | Explicit recipient email addresses for the draft send. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Buttondown API returns.

## Native endpoint

Through the native Buttondown API, this operation is `POST /emails/:id/send-draft` (base URL `https://api.buttondown.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-draft-email.md) for the provider-specific parameters and requirements.

