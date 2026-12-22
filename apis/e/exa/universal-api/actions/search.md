# Exa: Search

Finds relevant search results in Exa.

```
POST https://connect.mindcloud.co/v2/universal/apps/exa/actions/search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/search/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exa/actions/search/run', {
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
| `query` | string | yes | The query string for the search. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `additionalQueries[]` | array<string> | no | Additional query variations for deep search. Only works with type="deep". When provided, these queries are used alongside the main query for comprehensive results. |
| `type` | string | no | The type of search. Neural uses an embeddings-based model, auto (default) intelligently combines available search methods, fast uses streamlined versions of the neural model, and deep provides comprehensive search with query expansion and detailed context. Default: `auto`. |
| `category` | string | no | A data category to focus on. |
| `userLocation` | string | no | The two-letter ISO country code of the user, e.g. US. |
| `numResults` | number | no | Number of results to return (up to thousands of results available for custom plans) Default: `10`. |
| `includeDomains[]` | array<string> | no | List of domains to include in the search. If specified, results will only come from these domains. |
| `excludeDomains[]` | array<string> | no | List of domains to exclude from search results. If specified, no results will be returned from these domains. |
| `startCrawlDate` | date | no | Crawl date refers to the date that Exa discovered a link. Results will include links that were crawled after this date. Must be specified in ISO 8601 format. |
| `endCrawlDate` | date | no | Crawl date refers to the date that Exa discovered a link. Results will include links that were crawled before this date. Must be specified in ISO 8601 format. |
| `startPublishedDate` | date | no | Only links with a published date after this will be returned. Must be specified in ISO 8601 format. |
| `endPublishedDate` | date | no | Only links with a published date before this will be returned. Must be specified in ISO 8601 format. |
| `includeText[]` | array<string> | no | List of strings that must be present in webpage text of results. Currently, only 1 string is supported, of up to 5 words. |
| `excludeText[]` | array<string> | no | List of strings that must not be present in webpage text of results. Currently, only 1 string is supported, of up to 5 words. Checks from the first 1000 words of the webpage text. |
| `context.maxCharacters` | number | no | Maximum character limit. |
| `contents` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "entities": [
        {}
      ],
      "extras": {},
      "favicon": "string",
      "highlights": [
        "string"
      ],
      "highlightScores": [
        1
      ],
      "id": "string",
      "image": "string",
      "publishedDate": "2026-05-07T12:00:00.000Z",
      "score": 1,
      "subpages": [
        {}
      ],
      "summary": "string",
      "text": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `entities` | array<object> |  |
| `extras` | object |  |
| `favicon` | string |  |
| `highlights` | array<string> |  |
| `highlightScores` | array<number> |  |
| `id` | string |  |
| `image` | string |  |
| `publishedDate` | date |  |
| `score` | number |  |
| `subpages` | array<object> |  |
| `summary` | string |  |
| `text` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Exa API, this operation is `POST /search` (base URL `https://api.exa.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search.md) for the provider-specific parameters and requirements.

