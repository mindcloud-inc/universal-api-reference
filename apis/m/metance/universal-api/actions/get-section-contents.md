# Metance: Get Section Contents

Retrieves contents from a specific Metance section.

```
POST https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-section-contents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metance `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-section-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "section": "string",
    "count": 1,
    "pageSize": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-section-contents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "section": "string",
      "count": 1,
      "pageSize": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `section` | string | yes | Section name to load contents from, such as Home. |
| `count` | number | yes | Maximum number of contents to return. |
| `pageSize` | number | yes | Page size used by the Metance contents feed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answerCount": 1,
      "contentText": "string",
      "contentUrl": "https://example.com",
      "folderName": "Ava Chen",
      "id": 1,
      "name": "Ava Chen",
      "status": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answerCount` | number | Answer count |
| `contentText` | string | Content text |
| `contentUrl` | string | Content URL slug |
| `folderName` | string | Folder name |
| `id` | number | Content ID |
| `name` | string | Content name |
| `status` | number | Content status |
| `title` | string | Content title |

## Native endpoint

Through the native Metance API, this operation is `GET /contents` (base URL `https://api.metance.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-section-contents.md) for the provider-specific parameters and requirements.

