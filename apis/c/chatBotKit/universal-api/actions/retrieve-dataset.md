# ChatBotKit: Retrieve Dataset



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/retrieve-dataset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/retrieve-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/retrieve-dataset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datasetId` | string | yes | The ID of the dataset to retrieve |

## Response

```json
{
  "success": true,
  "data": [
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blueprintId` | string |  |
| `createdAt` | number |  |
| `description` | string |  |
| `id` | string |  |
| `matchInstruction` | string |  |
| `mismatchInstruction` | string |  |
| `name` | string |  |
| `recordMaxTokens` | number |  |
| `reranker` | string |  |
| `searchMaxRecords` | number |  |
| `searchMaxTokens` | number |  |
| `searchMinScore` | number |  |
| `separators` | string |  |
| `store` | string |  |
| `updatedAt` | number |  |
| `visibility` | string |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `GET /dataset/{datasetId}/fetch` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-dataset.md) for the provider-specific parameters and requirements.

