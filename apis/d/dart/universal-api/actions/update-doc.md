# Dart: Update Doc

Updates an existing doc in Dart.

```
POST https://connect.mindcloud.co/v2/universal/apps/dart/actions/update-doc/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dart/actions/update-doc/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dart/actions/update-doc/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no |  |
| `item.folder` | string | no |  |
| `item.id` | string | no |  |
| `item.text` | string | no |  |
| `item.title` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folder": "string",
      "htmlUrl": "https://example.com",
      "id": "string",
      "text": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder` | string |  |
| `htmlUrl` | string |  |
| `id` | string |  |
| `text` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Dart API, this operation is `PUT /docs/:id` (base URL `https://app.dartai.com/api/v0/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-doc.md) for the provider-specific parameters and requirements.

