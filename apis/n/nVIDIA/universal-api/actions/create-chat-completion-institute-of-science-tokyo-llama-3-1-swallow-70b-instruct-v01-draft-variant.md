# NVIDIA: Create Chat Completion (institute-of-science-tokyo/llama-3.1-swallow-70b-instruct-v01) (Draft Variant)

Creates a chat completion in NVIDIA using institute-of-science-tokyo/llama-3.1-swallow-70b-instruct-v01.

```
POST https://connect.mindcloud.co/v2/universal/apps/nVIDIA/actions/create-chat-completion-institute-of-science-tokyo-llama-3-1-swallow-70b-instruct-v01-draft-variant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NVIDIA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nVIDIA/actions/create-chat-completion-institute-of-science-tokyo-llama-3-1-swallow-70b-instruct-v01-draft-variant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nVIDIA/actions/create-chat-completion-institute-of-science-tokyo-llama-3-1-swallow-70b-instruct-v01-draft-variant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "choices": [
        {}
      ],
      "created": 1,
      "id": "string",
      "model": "string",
      "object": "string",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choices` | array<object> |  |
| `created` | number |  |
| `id` | string |  |
| `model` | string |  |
| `object` | string |  |
| `usage` | object |  |

## Native endpoint

Through the native NVIDIA API, this operation is `POST /v1/chat/completions` (base URL `https://integrate.api.nvidia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-chat-completion-institute-of-science-tokyo-llama-3-1-swallow-70b-instruct-v01-draft-variant.md) for the provider-specific parameters and requirements.

