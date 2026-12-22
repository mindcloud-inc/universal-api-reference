# Rossum: Create Document

Creates a new document in Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/create-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/create-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/create-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | file | yes | The file to upload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arrivedAt": "string",
      "attachmentStatus": {},
      "content": "string",
      "createdAt": "string",
      "creator": "string",
      "email": {},
      "id": 1,
      "mimeType": "string",
      "originalFileName": "Ava Chen",
      "parent": {},
      "s3Name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arrivedAt` | string |  |
| `attachmentStatus` | object |  |
| `content` | string |  |
| `createdAt` | string |  |
| `creator` | string |  |
| `email` | object |  |
| `id` | number |  |
| `mimeType` | string |  |
| `originalFileName` | string |  |
| `parent` | object |  |
| `s3Name` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Rossum API, this operation is `POST /documents` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-document.md) for the provider-specific parameters and requirements.

