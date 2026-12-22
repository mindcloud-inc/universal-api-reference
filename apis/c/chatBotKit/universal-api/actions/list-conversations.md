# ChatBotKit: List Conversations



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-conversations/run', {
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
          "backstory": "string",
          "botId": "string",
          "contactId": "string",
          "createdAt": 1,
          "datasetId": "string",
          "description": "string",
          "id": "string",
          "model": "string",
          "moderation": true,
          "name": "Ava Chen",
          "privacy": true,
          "skillsetId": "string",
          "spaceId": "string",
          "taskId": "string",
          "updatedAt": 1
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
| `items[].backstory` | string |  |
| `items[].botId` | string |  |
| `items[].contactId` | string |  |
| `items[].createdAt` | number |  |
| `items[].datasetId` | string |  |
| `items[].description` | string |  |
| `items[].id` | string |  |
| `items[].model` | string |  |
| `items[].moderation` | boolean |  |
| `items[].name` | string |  |
| `items[].privacy` | boolean |  |
| `items[].skillsetId` | string |  |
| `items[].spaceId` | string |  |
| `items[].taskId` | string |  |
| `items[].updatedAt` | number |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `GET /conversation/list` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversations.md) for the provider-specific parameters and requirements.

