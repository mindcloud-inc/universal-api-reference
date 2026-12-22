# ChatBotKit: List Bots



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-bots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/list-bots/run', {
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
| `cursor` | string | no | Cursor for fetching the next page. |
| `order` | list | no | Order of the paginated items. One of: `asc`, `desc`. |
| `take` | number | no | Number of items to retrieve. |
| `meta` | object | no | Filter bots by metadata. |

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
| `items[].blueprintId` | string |  |
| `items[].createdAt` | number |  |
| `items[].datasetId` | string |  |
| `items[].description` | string |  |
| `items[].id` | string |  |
| `items[].model` | string |  |
| `items[].moderation` | boolean |  |
| `items[].name` | string |  |
| `items[].privacy` | boolean |  |
| `items[].skillsetId` | string |  |
| `items[].updatedAt` | number |  |
| `items[].visibility` | string |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `GET /bot/list` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bots.md) for the provider-specific parameters and requirements.

