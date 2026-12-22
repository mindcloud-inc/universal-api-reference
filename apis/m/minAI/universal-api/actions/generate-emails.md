# 1minAI: Generate emails

Creates email message drafts in 1minAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/minAI/actions/generate-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1minAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minAI/actions/generate-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailType": "email",
    "prompt": "Write a customer follow-up email"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minAI/actions/generate-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailType": "email",
      "prompt": "Write a customer follow-up email"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailType` | list | yes | One of: `Email`, `Reply`. Default: `email`. |
| `prompt` | string | yes | Example: `Write a customer follow-up email`. |
| `tone` | string | no | Default: `Professional`. |
| `language` | string | no | Default: `English`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiRecord": {},
      "temporaryUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiRecord` | object |  |
| `temporaryUrl` | string |  |

## Native endpoint

Through the native 1minAI API, this operation is `POST /api/features` (base URL `https://api.1min.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-emails.md) for the provider-specific parameters and requirements.

