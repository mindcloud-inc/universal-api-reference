# Bedrijfsdata.nl: Search Web Pages



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/search-web-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/search-web-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/search-web-pages/run', {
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
| `q` | string | no | Keyword query for RAG search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "monthlyCredits": 1,
      "product": "string",
      "qna": "string",
      "related": [
        "string"
      ],
      "responseTime": 1,
      "results": [
        {
          "content": {},
          "description": "string",
          "snippets": "string",
          "title": "string",
          "url": "https://example.com"
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsUsed` | number |  |
| `creditsUsedMonth` | number |  |
| `monthlyCredits` | number |  |
| `product` | string |  |
| `qna` | string |  |
| `related[]` | string |  |
| `responseTime` | number |  |
| `results[].content` | object |  |
| `results[].description` | string |  |
| `results[].snippets` | string |  |
| `results[].title` | string |  |
| `results[].url` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /rag_search` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-web-pages.md) for the provider-specific parameters and requirements.

