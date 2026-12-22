# Grok: Retrieve Previous Response

Retrieves a previous response from Grok.

```
POST https://connect.mindcloud.co/v2/universal/apps/grok/actions/retrieve-previous-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/retrieve-previous-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "responseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grok/actions/retrieve-previous-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "responseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `responseId` | string | yes | Response identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": 1,
      "createdAt": 1,
      "id": "string",
      "model": "string",
      "object": "string",
      "output": [
        {
          "content": [
            {
              "text": "string",
              "type": "string"
            }
          ],
          "id": "string",
          "role": "string",
          "status": "string",
          "type": "string"
        }
      ],
      "status": "string",
      "usage": {
        "inputTokens": 1,
        "outputTokens": 1,
        "totalTokens": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | number | Unix timestamp when the response completed. |
| `createdAt` | number | Unix timestamp when the response was created. |
| `id` | string | Response identifier. |
| `model` | string | Model used to generate the response. |
| `object` | string | Provider object type. |
| `output` | array<object> | Generated output items returned by xAI. |
| `output[].content` | array<object> | Content blocks for the output item. |
| `output[].content[].text` | string | Rendered text for the content block. |
| `output[].content[].type` | string | Content block type. |
| `output[].id` | string | Message item identifier. |
| `output[].role` | string | Role for the output item. |
| `output[].status` | string | Completion status for the output item. |
| `output[].type` | string | Output item type. |
| `status` | string | Lifecycle status of the response. |
| `usage` | object | Token usage metadata for the response. |
| `usage.inputTokens` | number | Input token count. |
| `usage.outputTokens` | number | Output token count. |
| `usage.totalTokens` | number | Total token count. |

## Native endpoint

Through the native Grok API, this operation is `GET /v1/responses/:response_id` (base URL `https://api.x.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-previous-response.md) for the provider-specific parameters and requirements.

