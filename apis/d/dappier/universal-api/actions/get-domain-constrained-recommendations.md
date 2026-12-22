# Dappier: Get Domain-Constrained Recommendations

Retrieves AI article recommendations from Dappier for a specified domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/dappier/actions/get-domain-constrained-recommendations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dappier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dappier/actions/get-domain-constrained-recommendations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataModelId": "dm_01j1sz8t3qe6v9g8ad102kvmqn",
    "query": "dog care tips",
    "ref": "iheartdogs.com",
    "numArticlesRef": "3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dappier/actions/get-domain-constrained-recommendations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataModelId": "dm_01j1sz8t3qe6v9g8ad102kvmqn",
      "query": "dog care tips",
      "ref": "iheartdogs.com",
      "numArticlesRef": "3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataModelId` | string | yes | Data model ID, starting with dm_. Default: `dm_01j1sz8t3qe6v9g8ad102kvmqn`. Example: `dm_01j1sz8t3qe6v9g8ad102kvmqn`. |
| `query` | string | yes | Natural language query, keyword, or URL. Default: `dog care tips`. Example: `dog care tips`. |
| `ref` | string | yes | The site domain where AI recommendations are being displayed. Default: `iheartdogs.com`. Example: `iheartdogs.com`. |
| `numArticlesRef` | number | yes | The minimum number of articles from the ref domain. Default: `3`. Example: `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "imageUrl": "https://example.com",
      "previewContent": "string",
      "pubdate": "string",
      "pubdateUnix": 1,
      "score": 1,
      "site": "string",
      "siteDomain": "string",
      "sourceUrl": "https://example.com",
      "summary": "string",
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
| `imageUrl` | string |  |
| `previewContent` | string |  |
| `pubdate` | string |  |
| `pubdateUnix` | number |  |
| `score` | number |  |
| `site` | string |  |
| `siteDomain` | string |  |
| `sourceUrl` | string |  |
| `summary` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Dappier API, this operation is `POST /app/v2/search` (base URL `https://api.dappier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-constrained-recommendations.md) for the provider-specific parameters and requirements.

