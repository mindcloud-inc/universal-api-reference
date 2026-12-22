# Orq.ai: Retrieve Response

Retrieves a response from Orq.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/orqai/actions/retrieve-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orq.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orqai/actions/retrieve-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "responseId": "orq_resp_test"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orqai/actions/retrieve-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "responseId": "orq_resp_test"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `responseId` | string | yes | Response ID from the Orq.ai path parameter. Example: `orq_resp_test`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "background": true,
      "completedAt": 1,
      "createdAt": 1,
      "id": "string",
      "input": [
        {
          "content": [
            {
              "text": "string",
              "type": "string"
            }
          ],
          "id": "string",
          "role": "string",
          "type": "string"
        }
      ],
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
      "temperature": 1,
      "tools": [
        {
          "type": "string"
        }
      ],
      "topP": 1,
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
| `background` | boolean |  |
| `completedAt` | number |  |
| `createdAt` | number |  |
| `id` | string |  |
| `input[].content[].text` | string |  |
| `input[].content[].type` | string |  |
| `input[].id` | string |  |
| `input[].role` | string |  |
| `input[].type` | string |  |
| `model` | string |  |
| `object` | string |  |
| `output[].content[].text` | string |  |
| `output[].content[].type` | string |  |
| `output[].id` | string |  |
| `output[].role` | string |  |
| `output[].status` | string |  |
| `output[].type` | string |  |
| `status` | string |  |
| `temperature` | number |  |
| `tools[].type` | string |  |
| `topP` | number |  |
| `usage.inputTokens` | number |  |
| `usage.outputTokens` | number |  |
| `usage.totalTokens` | number |  |

## Native endpoint

Through the native Orq.ai API, this operation is `GET /v3/router/responses/[:response_id]` (base URL `https://api.orq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-response.md) for the provider-specific parameters and requirements.

