# ChatBot: Get Story

Retrieves chatbot story details from ChatBot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-story/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-story/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storyId": "69bae96bb878760007d62dfb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-story/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storyId": "69bae96bb878760007d62dfb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storyId` | string | yes | The required ChatBot story ID from the request path. Example: `69bae96bb878760007d62dfb`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "diagram": {},
      "history": {},
      "id": "string",
      "name": "Ava Chen",
      "published": true,
      "settings": {},
      "state": {},
      "userSettings": {},
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `diagram` | object |  |
| `history` | object |  |
| `id` | string |  |
| `name` | string |  |
| `published` | boolean |  |
| `settings` | object |  |
| `state` | object |  |
| `userSettings` | object |  |
| `version` | number |  |

## Native endpoint

Through the native ChatBot API, this operation is `GET /v2/stories/:storyId` (base URL `https://api.chatbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-story.md) for the provider-specific parameters and requirements.

