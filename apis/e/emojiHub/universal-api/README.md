# <img src="https://images.mindcloud.co/apps/icons/favicon_1781889595385.png" alt="EmojiHub logo" width="28" height="28"> EmojiHub: Universal API

Browse random emojis and lists by category, group, or search

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emojiHub/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com/cheatsnake/emojihub
- **Vendor API docs:** https://github.com/cheatsnake/emojihub

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Emoji](actions/get-random-emoji.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emojiHub/actions/get-random-emoji/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Emoji Categories](actions/list-emoji-categories.md) | read | Lists all categories available in EmojiHub. |

### Emoji

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Emoji](actions/get-random-emoji.md) | read | Retrieves a random emoji from EmojiHub. |
| [Get Random Emoji By Category](actions/get-random-emoji-by-category.md) | read | Retrieves a random emoji from a selected EmojiHub category. |
| [Get Random Emoji By Group](actions/get-random-emoji-by-group.md) | read | Retrieves a random emoji from a selected EmojiHub group. |
| [Get Similar Emojis](actions/get-similar-emojis.md) | read | Retrieves emojis similar to a selected emoji name. |
| [List Emojis](actions/list-emojis.md) | read | Lists all emojis available in EmojiHub. |
| [List Emojis By Category](actions/list-emojis-by-category.md) | read | Lists emojis in a selected EmojiHub category. |
| [List Emojis By Group](actions/list-emojis-by-group.md) | read | Lists emojis in a selected EmojiHub group. |
| [Search Emojis](actions/search-emojis.md) | read | Searches EmojiHub emojis by name. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Emoji Groups](actions/list-emoji-groups.md) | read | Lists all groups available in EmojiHub. |

