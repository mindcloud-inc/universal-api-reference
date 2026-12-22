# You.com: Search Images

Retrieves image search results from You.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/youcom/actions/search-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a You.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youcom/actions/search-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youcom/actions/search-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Image search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "images": {
        "results": [
          [
            {}
          ]
        ]
      },
      "metadata": {
        "query": "string",
        "searchUuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images` | object | Top-level image search response. |
| `images.results[]` | array<object> | Image search result items. |
| `images.results[].imageUrl` | string | Direct image URL. |
| `images.results[].pageUrl` | string | Source page URL for the image result. |
| `images.results[].title` | string | Image result title. |
| `metadata` | object | Image search metadata. |
| `metadata.query` | string | Echoed image search query. |
| `metadata.searchUuid` | string | Search request identifier. |

## Native endpoint

Through the native You.com API, this operation is `GET https://image-search.ydc-index.io/images` (base URL `https://api.you.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-images.md) for the provider-specific parameters and requirements.

