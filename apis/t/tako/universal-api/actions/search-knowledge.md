# Tako: Search Knowledge

Searches Tako Knowledge Cards with natural language.

```
POST https://connect.mindcloud.co/v2/universal/apps/tako/actions/search-knowledge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tako `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/search-knowledge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inputs.text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tako/actions/search-knowledge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inputs.text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inputs.searchEffort` | string | no | Optional search depth. Provider docs describe `fast`, `deep`, and `auto` modes. |
| `inputs.text` | string | yes | Natural-language query text to send to Tako. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "outputs": {},
      "request_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `outputs` | object | Search output payload containing returned knowledge cards and optional answer text. |
| `request_id` | string | Unique request identifier returned by Tako. |

## Native endpoint

Through the native Tako API, this operation is `POST /v1/knowledge_search` (base URL `https://tako.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-knowledge.md) for the provider-specific parameters and requirements.

