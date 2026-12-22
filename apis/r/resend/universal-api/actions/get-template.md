# Resend: Get Template

Retrieves a template from Resend.

```
POST https://connect.mindcloud.co/v2/universal/apps/resend/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resend/actions/get-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/resend/actions/get-template/run', {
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
| `id` | string | yes | Template identifier or alias. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "from": "string",
      "hasUnpublishedVersions": true,
      "html": "string",
      "id": "string",
      "name": "Ava Chen",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "replyTo": [
        "string"
      ],
      "status": "string",
      "subject": "string",
      "text": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string | Template alias, when present. |
| `createdAt` | date | When the template was created. |
| `from` | string | Sender email address, when present. |
| `hasUnpublishedVersions` | boolean | Whether unpublished changes exist. |
| `html` | string | HTML content of the template. |
| `id` | string | Template identifier. |
| `name` | string | Template name. |
| `publishedAt` | date | When the template was published, when present. |
| `replyTo` | array<string> | Reply-to email addresses, when present. |
| `status` | string | Template publication status. |
| `subject` | string | Template subject line, when present. |
| `text` | string | Plain-text content of the template, when present. |
| `updatedAt` | date | When the template was last updated. |

## Native endpoint

Through the native Resend API, this operation is `GET /templates/:id` (base URL `https://api.resend.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

