# Wikibot: Search Knowledge Base

Finds knowledge base articles in Wikibot by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/search-knowledge-base/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wikibot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/search-knowledge-base/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "How do I reset my password?"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wikibot/actions/search-knowledge-base/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "How do I reset my password?"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Search query. Example: `How do I reset my password?`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | string | no | Number of records to skip. Example: `0`. |
| `take` | string | no | Number of records to return. Example: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articles": [
        {
          "content": "string",
          "indexedAt": "string",
          "link": "https://example.com",
          "title": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articles` | array<object> | Relevant knowledge base article results. |
| `articles[].content` | string | Article content excerpt. |
| `articles[].indexedAt` | string | Indexed timestamp. |
| `articles[].link` | string | Article link. |
| `articles[].title` | string | Article title. |

## Native endpoint

Through the native Wikibot API, this operation is `GET /bot/search` (base URL `https://api.wikibot.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-knowledge-base.md) for the provider-specific parameters and requirements.

