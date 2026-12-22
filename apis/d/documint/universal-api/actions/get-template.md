# Documint: Get Template

Retrieves a template from Documint by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/documint/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documint/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "69bac297724eda8b0297192e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documint/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "69bac297724eda8b0297192e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Documint template ID. Example: `69bac297724eda8b0297192e`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated list of fields to include in the returned template. Example: `name,thumbnail`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "id": "string",
      "name": "Ava Chen",
      "options": {},
      "tags": [
        "string"
      ],
      "testData": {},
      "thumbnail": {},
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Template creation timestamp. |
| `id` | string | Template ID. |
| `name` | string | Template name. |
| `options` | object | Template document options. |
| `tags` | array<string> | Template tags. |
| `testData` | object | Template sample merge data. |
| `thumbnail` | object | Template thumbnail metadata. |
| `type` | string | Template type. |
| `updatedAt` | string | Template update timestamp. |

## Native endpoint

Through the native Documint API, this operation is `GET /templates/:id` (base URL `https://api.documint.me/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

