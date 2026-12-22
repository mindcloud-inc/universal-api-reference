# Document360: Get Document by URL Path



```
POST https://connect.mindcloud.co/v2/universal/apps/document360/actions/get-document-by-url-path/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/get-document-by-url-path/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/document360/actions/get-document-by-url-path/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `url` | string | yes | The relative URL path |
| `applyRedirection` | boolean | no | Whether to apply active redirection rules |
| `isForDisplay` | boolean | no | Expand snippets and variables for display |
| `isPublished` | boolean | no | Whether to fetch the latest published version |
| `appendSASToken` | boolean | no | Whether to append SAS tokens for images and files |

## Response

```json
{
  "success": true,
  "data": [
    {
      "article": {},
      "category": {},
      "documentType": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `article` | object |  |
| `category` | object |  |
| `documentType` | number |  |

## Native endpoint

Through the native Document360 API, this operation is `GET /v2/Project/Document` (base URL `https://apihub.document360.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-by-url-path.md) for the provider-specific parameters and requirements.

