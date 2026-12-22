# ChatBotKit: Fetch Bot



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/fetch-bot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/fetch-bot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/fetch-bot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | string | yes | The ID of the bot to retrieve |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backstory": "string",
      "blueprintId": "string",
      "createdAt": 1,
      "datasetId": "string",
      "description": "string",
      "id": "string",
      "model": "string",
      "moderation": true,
      "name": "Ava Chen",
      "privacy": true,
      "skillsetId": "string",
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
| `backstory` | string |  |
| `blueprintId` | string |  |
| `createdAt` | number |  |
| `datasetId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `model` | string |  |
| `moderation` | boolean |  |
| `name` | string |  |
| `privacy` | boolean |  |
| `skillsetId` | string |  |
| `updatedAt` | number |  |
| `visibility` | string |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `GET /bot/{botId}/fetch` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-bot.md) for the provider-specific parameters and requirements.

