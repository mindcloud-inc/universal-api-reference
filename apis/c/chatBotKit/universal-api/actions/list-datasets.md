# ChatBotKit: List Datasets



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-datasets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-datasets/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | The cursor to use for pagination |
| `order` | list | no | The order of the paginated items One of: `asc`, `desc`. |
| `take` | number | no | The number of items to retrieve |
| `meta` | object | no | Key-value pairs to filter the partner users by metadata |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "items": [
        {
          "blueprintId": "string",
          "createdAt": 1,
          "description": "string",
          "id": "string",
          "matchInstruction": "string",
          "mismatchInstruction": "string",
          "name": "Ava Chen",
          "recordMaxTokens": 1,
          "reranker": "string",
          "searchMaxRecords": 1,
          "searchMaxTokens": 1,
          "searchMinScore": 1,
          "separators": "string",
          "store": "string",
          "updatedAt": 1,
          "visibility": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cursor` | string |  |
| `items[].blueprintId` | string |  |
| `items[].createdAt` | number |  |
| `items[].description` | string |  |
| `items[].id` | string |  |
| `items[].matchInstruction` | string |  |
| `items[].mismatchInstruction` | string |  |
| `items[].name` | string |  |
| `items[].recordMaxTokens` | number |  |
| `items[].reranker` | string |  |
| `items[].searchMaxRecords` | number |  |
| `items[].searchMaxTokens` | number |  |
| `items[].searchMinScore` | number |  |
| `items[].separators` | string |  |
| `items[].store` | string |  |
| `items[].updatedAt` | number |  |
| `items[].visibility` | string |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `GET /dataset/list` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-datasets.md) for the provider-specific parameters and requirements.

