# ChatBotKit: Search Dataset



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/search-dataset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/search-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "string",
    "search": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/search-dataset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": "string",
      "search": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datasetId` | string | yes | The ID of the dataset to search |
| `search` | string | yes | Search query for the dataset |
| `filter` | object | no | Filter object for dataset search |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "records": [
        {
          "id": "string",
          "score": 1,
          "source": "string",
          "text": "string"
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
| `id` | string |  |
| `records[].id` | string |  |
| `records[].score` | number |  |
| `records[].source` | string |  |
| `records[].text` | string |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `POST /dataset/{datasetId}/search` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-dataset.md) for the provider-specific parameters and requirements.

