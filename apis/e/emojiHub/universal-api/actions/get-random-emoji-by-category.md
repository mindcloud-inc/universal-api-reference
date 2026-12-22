# EmojiHub: Get Random Emoji By Category

Retrieves a random emoji from a selected EmojiHub category.

```
POST https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/get-random-emoji-by-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmojiHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/get-random-emoji-by-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "activities"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/get-random-emoji-by-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "activities"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | list<string> | yes | Emoji category in kebab-case format. One of: `activities`, `animals-and-nature`, `flags`, `food-and-drink`, `objects`, `smileys-and-people`, `symbols`, `travel-and-places`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "group": "string",
      "htmlCode": [
        "string"
      ],
      "name": "Ava Chen",
      "unicode": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Top-level EmojiHub category. |
| `group` | string | EmojiHub group label. |
| `htmlCode` | array<string> | HTML entity codes for the emoji. |
| `name` | string | Emoji display name. |
| `unicode` | array<string> | Unicode code points for the emoji. |

## Native endpoint

Through the native EmojiHub API, this operation is `GET /random/category/:category` (base URL `https://emojihub.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-emoji-by-category.md) for the provider-specific parameters and requirements.

