# <img src="https://images.mindcloud.co/apps/icons/75ba7dbb-9da9-4c76-8e3a-4a9540cb7fd0-8_1775841730218.png" alt="KLIPY logo" width="28" height="28"> KLIPY: Universal API

Search, browse, and share KLIPY GIFs, stickers, clips, and memes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kLIPY/latest
- **Category:** Marketing / Social Media
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://klipy.com/
- **Vendor API docs:** https://docs.klipy.com/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List GIF Categories](actions/list-gif-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kLIPY/actions/list-gif-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Ai Emoji

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI Emoji Items](actions/get-ai-emoji-items.md) | read | Retrieves AI emojis from KLIPY by ID or slug. |
| [List Trending AI Emojis](actions/list-trending-ai-emojis.md) | read | Retrieves trending AI emojis from KLIPY. |
| [Search AI Emojis](actions/search-ai-emojis.md) | read | Finds AI emojis in KLIPY by search term. |

### Ai Emoji Category

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Emoji Categories](actions/list-ai-emoji-categories.md) | read | Retrieves available AI emoji categories from KLIPY. |

### Autocomplete Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Autocomplete Suggestions](actions/get-autocomplete-suggestions.md) | read | Retrieves autocomplete suggestions from KLIPY for a query. |

### Clip

| Action | Operation | Description |
| --- | --- | --- |
| [Get Clip Items](actions/get-clip-items.md) | read | Retrieves clips from KLIPY by ID or slug. |
| [List Trending Clips](actions/list-trending-clips.md) | read | Retrieves current trending clips from KLIPY. |
| [Search Clips](actions/search-clips.md) | read | Finds clips in KLIPY by search term. |

### Clip Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Clip Categories](actions/list-clip-categories.md) | read | Retrieves available clip categories from KLIPY. |

### Gif

| Action | Operation | Description |
| --- | --- | --- |
| [Get GIF Items](actions/get-gif-items.md) | read | Retrieves GIFs from KLIPY by ID or slug. |
| [List Trending GIFs](actions/list-trending-gi-fs.md) | read | Retrieves current trending GIFs from KLIPY. |
| [Search GIFs](actions/search-gi-fs.md) | read | Finds GIFs in KLIPY by search term. |

### Gif Category

| Action | Operation | Description |
| --- | --- | --- |
| [List GIF Categories](actions/list-gif-categories.md) | read | Retrieves available GIF categories from KLIPY. |

### Meme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meme Items](actions/get-meme-items.md) | read | Retrieves memes from KLIPY by ID or slug. |
| [List Trending Memes](actions/list-trending-memes.md) | read | Retrieves current trending memes from KLIPY. |
| [Search Memes](actions/search-memes.md) | read | Finds memes in KLIPY by search term. |

### Meme Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Meme Categories](actions/list-meme-categories.md) | read | Retrieves available meme categories from KLIPY. |

### Search Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Suggestions](actions/get-search-suggestions.md) | read | Retrieves search suggestions from KLIPY for a query. |

### Sticker

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sticker Items](actions/get-sticker-items.md) | read | Retrieves stickers from KLIPY by ID or slug. |
| [List Trending Stickers](actions/list-trending-stickers.md) | read | Retrieves current trending stickers from KLIPY. |
| [Search Stickers](actions/search-stickers.md) | read | Finds stickers in KLIPY by search term. |

### Sticker Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Sticker Categories](actions/list-sticker-categories.md) | read | Retrieves available sticker categories from KLIPY. |

