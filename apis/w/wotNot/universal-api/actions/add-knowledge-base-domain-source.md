# WotNot: Add Knowledge Base Domain Source

Adds a domain source to a WotNot knowledge base.

```
POST https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/add-knowledge-base-domain-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WotNot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/add-knowledge-base-domain-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": 1,
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/add-knowledge-base-domain-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": 1,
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
| `knowledgeBaseId` | number | yes | Knowledge base ID |
| `url` | string | yes | Domain URL to crawl |
| `excludeUrls` | string | no | Optional URLs to exclude |
| `refreshFrequency` | string | no | Optional refresh frequency |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain_id": 1,
      "ok": true,
      "request_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain_id` | number |  |
| `ok` | boolean |  |
| `request_id` | string |  |

## Native endpoint

Through the native WotNot API, this operation is `POST /v1/ai/knowledge-base/:knowledge_base_id/data-sources/domain` (base URL `https://api.wotnot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-knowledge-base-domain-source.md) for the provider-specific parameters and requirements.

