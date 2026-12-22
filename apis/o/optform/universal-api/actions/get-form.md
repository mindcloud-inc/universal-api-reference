# Optform: Get Form

Retrieves a form from Optform.

```
POST https://connect.mindcloud.co/v2/universal/apps/optform/actions/get-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optform/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "ypo_HH12jj"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optform/actions/get-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "ypo_HH12jj"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Example: `ypo_HH12jj`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "buttonText": "string",
      "content": "string",
      "coverImageUrl": "https://example.com",
      "description": "string",
      "design": {},
      "designSettings": "string",
      "Etag": "string",
      "id": "string",
      "lastModifiedDateTime": "string",
      "name": "Ava Chen",
      "quiz": "string",
      "settings": {},
      "share": {},
      "status": "string",
      "subtitle": "string",
      "tagline": "string",
      "tenantId": "string",
      "textAlign": "string",
      "title": "string",
      "type": "string",
      "userId": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buttonText` | string |  |
| `content` | string |  |
| `coverImageUrl` | string |  |
| `description` | string |  |
| `design` | object |  |
| `designSettings` | string |  |
| `Etag` | string |  |
| `id` | string |  |
| `lastModifiedDateTime` | string |  |
| `name` | string |  |
| `quiz` | string |  |
| `settings` | object |  |
| `share` | object |  |
| `status` | string |  |
| `subtitle` | string |  |
| `tagline` | string |  |
| `tenantId` | string |  |
| `textAlign` | string |  |
| `title` | string |  |
| `type` | string |  |
| `userId` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Optform API, this operation is `GET /api/Form/:id` (base URL `https://optform.azure-api.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form.md) for the provider-specific parameters and requirements.

