# <img src="https://images.mindcloud.co/apps/icons/giphy_1773267023659.png" alt="Giphy logo" width="28" height="28"> Giphy: Universal API

Giphy: Search, discover, and share GIFs, stickers, and clips

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/giphy/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://giphy.com
- **Vendor API docs:** https://developers.giphy.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random ID](actions/get-random-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giphy/actions/get-random-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Analytics Event

| Action | Operation | Description |
| --- | --- | --- |
| [Register Content Action](actions/register-content-action.md) | create | Registers a GIF or sticker interaction in Giphy analytics. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List GIF Categories](actions/list-gif-categories.md) | read | Retrieves GIF categories from Giphy. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Search Channels](actions/search-channels.md) | read | Finds channels in Giphy by search term. |

### Clip

| Action | Operation | Description |
| --- | --- | --- |
| [List Trending Clips](actions/list-trending-clips.md) | read | Retrieves trending clips from Giphy. |
| [Search Clips](actions/search-clips.md) | read | Finds clips in Giphy by search phrase. |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content by ID](actions/get-content-by-id.md) | read | Retrieves GIF, sticker, or clip content from Giphy by ID. |
| [Get Content by IDs](actions/get-content-by-ids.md) | read | Retrieves GIF, sticker, or clip content from Giphy by IDs. |

### Emoji

| Action | Operation | Description |
| --- | --- | --- |
| [Get Emoji Variations](actions/get-emoji-variations.md) | read | Retrieves emoji variations from Giphy by ID. |
| [List Emoji](actions/list-emoji.md) | read | Retrieves emoji from Giphy. |

### Gif

| Action | Operation | Description |
| --- | --- | --- |
| [Get GIF by ID](actions/get-gif-by-id.md) | read | Retrieves a GIF from Giphy by ID. |
| [Get GIFs by ID](actions/get-gifs-by-id.md) | read | Retrieves multiple GIFs from Giphy by ID. |
| [Get Random GIF](actions/get-random-gif.md) | read | Retrieves a random GIF from Giphy. |
| [List Trending GIFs](actions/list-trending-gifs.md) | read | Retrieves trending GIFs from Giphy. |
| [Search GIFs](actions/search-gifs.md) | read | Finds GIFs in Giphy by search phrase. |
| [Translate to GIF](actions/translate-to-gif.md) | read | Translates a phrase into a GIF in Giphy. |
| [Upload GIF](actions/upload-gif.md) | create | Uploads a GIF to Giphy. |

### Random Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random ID](actions/get-random-id.md) | read | Retrieves a random ID from Giphy. |

### Search Term

| Action | Operation | Description |
| --- | --- | --- |
| [List Trending Search Terms](actions/list-trending-search-terms.md) | read | Retrieves trending search terms from Giphy. |

### Sticker

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Sticker](actions/get-random-sticker.md) | read | Retrieves a random sticker from Giphy. |
| [List Trending Stickers](actions/list-trending-stickers.md) | read | Retrieves trending stickers from Giphy. |
| [Search Stickers](actions/search-stickers.md) | read | Finds stickers in Giphy by search phrase. |
| [Translate to Sticker](actions/translate-to-sticker.md) | read | Translates a phrase into a sticker in Giphy. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete GIF Tags](actions/autocomplete-gif-tags.md) | read | Finds autocomplete tag terms for GIFs in Giphy. |
| [Get Related Tag Terms](actions/get-related-tag-terms.md) | read | Retrieves related tag terms from Giphy by term. |

