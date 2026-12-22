# Morph: Search Code With WarpGrep

Searches code with Morph WarpGrep.

```
POST https://connect.mindcloud.co/v2/universal/apps/morph/actions/search-code-with-warp-grep/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morph/actions/search-code-with-warp-grep/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morph/actions/search-code-with-warp-grep/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messages[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messages[]` | array<object> | yes | WarpGrep conversation containing the system prompt, user search request, and any tool-call turns. |
| `temperature` | number | no | Sampling temperature. Use 0 for deterministic search behavior. Default: `0`. |
| `maxTokens` | number | no | Maximum number of tokens to generate per response. Default: `2048`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Morph API returns.

## Native endpoint

Through the native Morph API, this operation is `POST /chat/completions` (base URL `https://api.morphllm.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-code-with-warp-grep.md) for the provider-specific parameters and requirements.

