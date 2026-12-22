# Mona AI: Get Company Knowledge

Retrieves company knowledge from Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-company-knowledge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-company-knowledge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "permission": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-company-knowledge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "permission": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | no | Knowledge category to retrieve. |
| `limit` | number | no | Maximum knowledge records to return. |
| `offset` | number | no | Offset for knowledge records. |
| `permission` | string | yes | Mona permission string required by the knowledge endpoint. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mona AI API returns.

## Native endpoint

Through the native Mona AI API, this operation is `POST /companyKnowledge/getKnowledge` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-knowledge.md) for the provider-specific parameters and requirements.

