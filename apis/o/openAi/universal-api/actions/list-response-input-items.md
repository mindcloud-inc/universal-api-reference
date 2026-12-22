# Open AI: List Response Input Items

Retrieves input items from a response in Open AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-response-input-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-response-input-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "response_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-response-input-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "response_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `response_id` | string | yes | The ID of the response whose input items are listed. |
| `limit` | date | no | Maximum number of input items to return. |
| `order` | list | no | Sort order for returned items. Default: `asc`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | string | no | Return items after this cursor. |
| `before` | string | no | Return items before this cursor. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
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
      "firstId": "string",
      "hasMore": true,
      "lastId": "string",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].content[].text` | string |  |
| `data[].content[].type` | string |  |
| `data[].id` | string |  |
| `data[].role` | string |  |
| `data[].status` | string |  |
| `data[].type` | string |  |
| `firstId` | string |  |
| `hasMore` | boolean |  |
| `lastId` | string |  |
| `object` | string |  |

## Native endpoint

Through the native Open AI API, this operation is `GET v1/responses/:response_id/input_items` (base URL `https://api.openai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-response-input-items.md) for the provider-specific parameters and requirements.

