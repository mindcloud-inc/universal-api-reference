# Tavily: Extract Content

Retrieves web page content from URLs with Tavily.

```
POST https://connect.mindcloud.co/v2/universal/apps/tavily/actions/extract-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tavily `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tavily/actions/extract-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urls[]": [
      "https://example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tavily/actions/extract-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urls[]": ["https://example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chunksPerSource` | number | no | Maximum number of relevant chunks to return per source when query is provided. |
| `extractDepth` | string | no | Extraction depth. Accepted values are basic or advanced. |
| `format` | string | no | Content format. Accepted values are markdown or text. |
| `includeFavicon` | boolean | no | Include the favicon URL for each result. |
| `includeImages` | boolean | no | Include extracted images in the response. |
| `includeUsage` | boolean | no | Include credit usage information in the response. |
| `query` | string | no | Optional user intent used to rerank extracted content chunks. |
| `timeout` | number | no | Maximum time in seconds to wait before timing out the extraction. |
| `urls[]` | array<string> | yes | One or more URLs to extract content from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "failed_results": [
        {}
      ],
      "request_id": "string",
      "response_time": 1,
      "results": [
        {}
      ],
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `failed_results` | array<object> | URLs that could not be processed. |
| `request_id` | string | Unique request identifier from Tavily. |
| `response_time` | number | Time in seconds it took to complete the request. |
| `results` | array<object> | Extracted content results for the requested URLs. |
| `usage` | object | Credit usage details for the request. |

## Native endpoint

Through the native Tavily API, this operation is `POST /extract` (base URL `https://api.tavily.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-content.md) for the provider-specific parameters and requirements.

