# LinkupAPI: Generate Response

Generates an OpenAI-style response through LinkupAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/generate-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkupAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/generate-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string",
    "model": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkupAPI/actions/generate-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string",
      "model": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | string | yes | The prompt or input to generate a response for. |
| `model` | string | yes | The Linkup model to use for response generation. One of: `0`, `1`. |
| `instructions` | string | no | Optional system-style instructions for the response. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | object | no | Optional text-format configuration object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "error": {},
      "id": "string",
      "model": "string",
      "object": "string",
      "output_text": "string",
      "output": [
        [
          {}
        ]
      ],
      "parallel_tool_calls": true,
      "tool_choice": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number | The Unix timestamp when the response was created. |
| `error` | object | The error payload when generation fails. |
| `id` | string | The Linkup response ID. |
| `model` | string | The Linkup model used to generate the response. |
| `object` | string | The response object type. |
| `output_text` | string | The generated response text. |
| `output[]` | array<object> | The structured output items returned by Linkup. |
| `parallel_tool_calls` | boolean | Whether Linkup executed parallel tool calls. |
| `tool_choice` | string | The tool-selection mode used by Linkup. |

## Native endpoint

Through the native LinkupAPI API, this operation is `POST /responses` (base URL `https://api.linkup.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-response.md) for the provider-specific parameters and requirements.

