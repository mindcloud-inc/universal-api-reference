# ScrapingDog: Get Google AI Overview

Retrieves Google AI Overview results through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-ai-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-ai-overview/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-ai-overview/run', {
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
| `query` | string | yes | Search query to run for Google AI Overview. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ai_overview": {
        "references": {
          "index": 1,
          "link": "https://example.com",
          "logo": "string",
          "snippet": "string",
          "source": "string",
          "title": "string"
        },
        "text_blocks": {
          "snippet": "string",
          "snippet_highlighted_words": "string",
          "type": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ai_overview` | object |  |
| `ai_overview.references` | array<object> |  |
| `ai_overview.references.index` | number |  |
| `ai_overview.references.link` | string |  |
| `ai_overview.references.logo` | string |  |
| `ai_overview.references.snippet` | string |  |
| `ai_overview.references.source` | string |  |
| `ai_overview.references.title` | string |  |
| `ai_overview.text_blocks` | array<object> |  |
| `ai_overview.text_blocks.snippet` | string |  |
| `ai_overview.text_blocks.snippet_highlighted_words` | string |  |
| `ai_overview.text_blocks.type` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google/ai_overview` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-google-ai-overview.md) for the provider-specific parameters and requirements.

