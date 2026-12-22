# QWIC: Add Knowledge Base Domain Data Source

Adds a domain data source to a QWIC knowledge base.

```
POST https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/add-knowledge-base-domain-data-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QWIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/add-knowledge-base-domain-data-source/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/add-knowledge-base-domain-data-source/run', {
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
| `knowledgeBaseId` | number | yes | The knowledge base ID. |
| `url` | string | yes | The domain URL to crawl. |
| `excludeUrls` | string | no | Optional excluded URLs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native QWIC API, this operation is `POST /v1/ai/knowledge-base/:knowledge_base_id/data-sources/domain` (base URL `https://app.qwic.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-knowledge-base-domain-data-source.md) for the provider-specific parameters and requirements.

