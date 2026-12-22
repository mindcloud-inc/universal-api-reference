# EmojiHub: List Emoji Categories

Lists all categories available in EmojiHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/list-emoji-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmojiHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/list-emoji-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/list-emoji-categories/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Emoji category label returned by EmojiHub. |

## Native endpoint

Through the native EmojiHub API, this operation is `GET /categories` (base URL `https://emojihub.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-emoji-categories.md) for the provider-specific parameters and requirements.

