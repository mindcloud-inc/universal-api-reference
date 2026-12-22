# AltText.Ai: Search Images

Searches images in your AltText.Ai library.

```
POST https://connect.mindcloud.co/v2/universal/apps/altTextAi/actions/search-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AltText.Ai `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/altTextAi/actions/search-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/altTextAi/actions/search-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search by asset ID, URL substring, or alt text content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "altText": "string",
      "altTexts": {},
      "assetId": "string",
      "createdAt": 1,
      "errorCode": "string",
      "errors": {},
      "metadata": {},
      "tags": [
        "string"
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `altText` | string |  |
| `altTexts` | object |  |
| `assetId` | string |  |
| `createdAt` | number |  |
| `errorCode` | string |  |
| `errors` | object |  |
| `metadata` | object |  |
| `tags` | array<string> |  |
| `url` | string |  |

## Native endpoint

Through the native AltText.Ai API, this operation is `GET /images/search` (base URL `https://alttext.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-images.md) for the provider-specific parameters and requirements.

