# <img src="https://images.mindcloud.co/apps/icons/lex-fridman-podcast_1776430046926.png" alt="Lex Fridman Podcast logo" width="28" height="28"> Lex Fridman Podcast: Universal API

Read Lex Fridman podcast posts, pages, media, and site metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lexFridmanPodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lexfridman.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Category](actions/get-category.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "3392"
  }
}'
```

## Actions (34)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Lex Fridman Podcast. |
| [Get Content Type](actions/get-content-type.md) | read | Retrieves a content type from Lex Fridman Podcast. |
| [Get OEmbed Embed](actions/get-oembed-embed.md) | read | Retrieves oEmbed data for a URL from Lex Fridman Podcast. |
| [Get OEmbed Namespace Info](actions/get-oembed-namespace-info.md) | read | Retrieves oEmbed namespace details from Lex Fridman Podcast. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Lex Fridman Podcast. |
| [Get Post](actions/get-post.md) | read | Retrieves a post from Lex Fridman Podcast. |
| [Get Site API Root](actions/get-site-api-root.md) | read | Retrieves site API root details from Lex Fridman Podcast. |
| [Get Status](actions/get-status.md) | read | Retrieves a content status from Lex Fridman Podcast. |
| [Get Taxonomy](actions/get-taxonomy.md) | read | Retrieves a taxonomy from Lex Fridman Podcast. |
| [Get WordPress Namespace Info](actions/get-wordpress-namespace-info.md) | read | Retrieves WordPress namespace details from Lex Fridman Podcast. |
| [List Blocks](actions/list-blocks.md) | read | Retrieves blocks from Lex Fridman Podcast. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Lex Fridman Podcast. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Lex Fridman Podcast. |
| [List Content Types](actions/list-content-types.md) | read | Retrieves content types from Lex Fridman Podcast. |
| [List Navigation Menus](actions/list-navigation-menus.md) | read | Retrieves navigation menus from Lex Fridman Podcast. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Lex Fridman Podcast. |
| [List Pattern Categories](actions/list-pattern-categories.md) | read | Retrieves pattern categories from Lex Fridman Podcast. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Lex Fridman Podcast. |
| [List Posts By Author](actions/list-posts-by-author.md) | read | Retrieves posts from Lex Fridman Podcast by author. |
| [List Posts By Category](actions/list-posts-by-category.md) | read | Retrieves posts from Lex Fridman Podcast by category. |
| [List Statuses](actions/list-statuses.md) | read | Retrieves content statuses from Lex Fridman Podcast. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Lex Fridman Podcast. |
| [List Taxonomies](actions/list-taxonomies.md) | read | Retrieves taxonomies from Lex Fridman Podcast. |
| [Search Categories](actions/search-categories.md) | read | Finds categories in Lex Fridman Podcast by search term. |
| [Search Content](actions/search-content.md) | read | Finds content in Lex Fridman Podcast by search term. |
| [Search Pages](actions/search-pages.md) | read | Finds pages in Lex Fridman Podcast by search term. |
| [Search Posts](actions/search-posts.md) | read | Finds posts in Lex Fridman Podcast by search term. |
| [Search Tags](actions/search-tags.md) | read | Finds tags in Lex Fridman Podcast by search term. |
| [Search Terms](actions/search-terms.md) | read | Finds terms in Lex Fridman Podcast by search term. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media](actions/get-media.md) | read | Retrieves a media item from Lex Fridman Podcast. |
| [List Media](actions/list-media.md) | read | Retrieves media items from Lex Fridman Podcast. |
| [Search Media](actions/search-media.md) | read | Finds media items in Lex Fridman Podcast by search term. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Lex Fridman Podcast. |
| [Search Users](actions/search-users.md) | read | Finds users in Lex Fridman Podcast by search term. |

