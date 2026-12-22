# WotNot: Get Knowledge Base Details

Retrieves a knowledge base from WotNot.

```
POST https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/get-knowledge-base-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WotNot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/get-knowledge-base-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/get-knowledge-base-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": 1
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "data_source": [
        {}
      ],
      "domains": [
        {}
      ],
      "id": 1,
      "last_trained_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "ok": true,
      "pagination": {},
      "total_data_sources": 1,
      "total_tokens": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data_source` | array<object> |  |
| `domains` | array<object> |  |
| `id` | number |  |
| `last_trained_at` | date |  |
| `name` | string |  |
| `ok` | boolean |  |
| `pagination` | object |  |
| `total_data_sources` | number |  |
| `total_tokens` | number |  |

## Native endpoint

Through the native WotNot API, this operation is `GET /v1/ai/knowledge-base/:knowledge_base_id` (base URL `https://api.wotnot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-knowledge-base-details.md) for the provider-specific parameters and requirements.

