# Vectara: Advanced Single Corpus Query

Retrieves advanced query results from a specific Vectara corpus.

```
POST https://connect.mindcloud.co/v2/universal/apps/vectara/actions/advanced-single-corpus-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vectara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectara/actions/advanced-single-corpus-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "corpusKey": "string",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectara/actions/advanced-single-corpus-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "corpusKey": "string",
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
| `corpusKey` | string | yes | Unique key of the corpus. |
| `query` | string | yes | Question or search text to run against the corpus. |
| `search.metadataFilter` | string | no | Metadata filter expression for corpus search results. |
| `search.limit` | number | no | Maximum number of results to retrieve before reranking. |
| `search.offset` | number | no | Number of search results to skip. |
| `generation.generationPresetName` | string | no | Generation preset to use for grounded generation. |
| `generation.maxUsedSearchResults` | number | no | Maximum number of top search results sent to generation. |
| `generation.responseLanguage` | string | no | Language code for the generated response. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search.lexicalInterpolation` | number | no | Blend factor between semantic and lexical retrieval. |
| `search.contextConfiguration` | object | no | Context window configuration for each search result. |
| `search.reranker` | object | no | Reranker configuration object. |
| `generation.promptTemplate` | string | no | Optional custom prompt template for generation. |
| `generation.modelParameters` | object | no | Optional model parameter overrides for generation. |
| `generation.citations` | object | no | Citation formatting configuration. |
| `generation.enableFactualConsistencyScore` | boolean | no | Whether to include a factual consistency score. |
| `streamResponse` | boolean | no | Whether to stream the query response. |
| `saveHistory` | boolean | no | Whether to save this query in history. |
| `intelligentQueryRewriting` | boolean | no | Enable query rewriting and metadata filter extraction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "factual_consistency_score": 1,
      "rendered_prompt": "string",
      "response_language": "string",
      "rewritten_queries": [
        {}
      ],
      "search_results": [
        {}
      ],
      "summary": "string",
      "warnings": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `factual_consistency_score` | number | Factual consistency score for the summary. |
| `rendered_prompt` | string | Rendered prompt sent to the LLM. |
| `response_language` | string | Response language. |
| `rewritten_queries` | array<object> | Rewritten queries generated for the request. |
| `search_results` | array<object> | Ranked search results. |
| `summary` | string | Summary of the query results. |
| `warnings` | array<string> | Non-fatal warnings from request processing. |

## Native endpoint

Through the native Vectara API, this operation is `POST /v2/corpora/:corpus_key/query` (base URL `https://api.vectara.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/advanced-single-corpus-query.md) for the provider-specific parameters and requirements.

