# <img src="https://images.mindcloud.co/apps/icons/crime-junkie-icon_1776433524358.png" alt="Crime Junkie Podcast logo" width="28" height="28"> Crime Junkie Podcast: Universal API

Access the public Crime Junkie Podcast RSS feed and WordPress JSON API to read episodes, posts, pages, media, taxonomies, authors, and site metadata from the official site.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crimeJunkiePodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 58
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crimejunkiepodcast.com/
- **Vendor API docs:** https://crimejunkiepodcast.com/wp-json/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Recent Episodes](actions/list-recent-episodes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crimeJunkiePodcast/actions/list-recent-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (58)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment Category](actions/get-attachment-category.md) | read | Retrieves an attachment category from Crime Junkie Podcast. |
| [Get Block](actions/get-block.md) | read | Retrieves a block from Crime Junkie Podcast. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Crime Junkie Podcast. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Crime Junkie Podcast. |
| [Get Content Type](actions/get-content-type.md) | read | Retrieves a content type from Crime Junkie Podcast. |
| [Get Dipi Content Category](actions/get-dipi-content-category.md) | read | Retrieves a Dipi content category from Crime Junkie Podcast. |
| [Get Dipi Media Category](actions/get-dipi-media-category.md) | read | Retrieves a Dipi media category from Crime Junkie Podcast. |
| [Get Fan Club Episode](actions/get-fan-club-episode.md) | read | Retrieves a fan club episode from Crime Junkie Podcast. |
| [Get Fan Club Tier](actions/get-fan-club-tier.md) | read | Retrieves a fan club tier from Crime Junkie Podcast. |
| [Get Good Tag](actions/get-good-tag.md) | read | Retrieves a good tag from Crime Junkie Podcast. |
| [Get Navigation Menu](actions/get-navigation-menu.md) | read | Retrieves a navigation menu from Crime Junkie Podcast. |
| [Get OEmbed Embed](actions/get-oembed-embed.md) | read | Retrieves oEmbed embed data from Crime Junkie Podcast. |
| [Get OEmbed Namespace Info](actions/get-oembed-namespace-info.md) | read | Retrieves oEmbed namespace information from Crime Junkie Podcast. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Crime Junkie Podcast. |
| [Get Pattern Category](actions/get-pattern-category.md) | read | Retrieves a pattern category from Crime Junkie Podcast. |
| [Get Popup Maker](actions/get-popup-maker.md) | read | Retrieves a popup maker from Crime Junkie Podcast. |
| [Get Post](actions/get-post.md) | read | Retrieves a post from Crime Junkie Podcast. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Crime Junkie Podcast. |
| [Get Project Category](actions/get-project-category.md) | read | Retrieves a project category from Crime Junkie Podcast. |
| [Get Project Tag](actions/get-project-tag.md) | read | Retrieves a project tag from Crime Junkie Podcast. |
| [Get Pruppet](actions/get-pruppet.md) | read | Retrieves a pruppet from Crime Junkie Podcast. |
| [Get Pruppet Category](actions/get-pruppet-category.md) | read | Retrieves a pruppet category from Crime Junkie Podcast. |
| [Get Site API Root](actions/get-site-api-root.md) | read | Retrieves the site API root from Crime Junkie Podcast. |
| [Get Status](actions/get-status.md) | read | Retrieves a status from Crime Junkie Podcast. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Crime Junkie Podcast. |
| [Get Taxonomy](actions/get-taxonomy.md) | read | Retrieves a taxonomy from Crime Junkie Podcast. |
| [Get The Good](actions/get-the-good.md) | read | Retrieves an entry from The Goods in Crime Junkie Podcast. |
| [Get WordPress Namespace Info](actions/get-wordpress-namespace-info.md) | read | Retrieves WordPress namespace information from Crime Junkie Podcast. |
| [List Attachment Categories](actions/list-attachment-categories.md) | read | Retrieves attachment categories from Crime Junkie Podcast. |
| [List Blocks](actions/list-blocks.md) | read | Retrieves blocks from Crime Junkie Podcast. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Crime Junkie Podcast. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Crime Junkie Podcast. |
| [List Content Types](actions/list-content-types.md) | read | Retrieves content types from Crime Junkie Podcast. |
| [List Dipi Content Categories](actions/list-dipi-content-categories.md) | read | Retrieves Dipi content categories from Crime Junkie Podcast. |
| [List Dipi Media Categories](actions/list-dipi-media-categories.md) | read | Retrieves Dipi media categories from Crime Junkie Podcast. |
| [List Fan Club Episodes](actions/list-fan-club-episodes.md) | read | Retrieves fan club episodes from Crime Junkie Podcast. |
| [List Fan Club Tiers](actions/list-fan-club-tiers.md) | read | Retrieves fan club tiers from Crime Junkie Podcast. |
| [List Good Tags](actions/list-good-tags.md) | read | Retrieves good tags from Crime Junkie Podcast. |
| [List Navigation Menus](actions/list-navigation-menus.md) | read | Retrieves navigation menus from Crime Junkie Podcast. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Crime Junkie Podcast. |
| [List Pattern Categories](actions/list-pattern-categories.md) | read | Retrieves pattern categories from Crime Junkie Podcast. |
| [List Popup Makers](actions/list-popup-makers.md) | read | Retrieves popup makers from Crime Junkie Podcast. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Crime Junkie Podcast. |
| [List Project Categories](actions/list-project-categories.md) | read | Retrieves project categories from Crime Junkie Podcast. |
| [List Project Tags](actions/list-project-tags.md) | read | Retrieves project tags from Crime Junkie Podcast. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Crime Junkie Podcast. |
| [List Pruppet Categories](actions/list-pruppet-categories.md) | read | Retrieves pruppet categories from Crime Junkie Podcast. |
| [List Pruppets](actions/list-pruppets.md) | read | Retrieves pruppets from Crime Junkie Podcast. |
| [List Recent Episodes](actions/list-recent-episodes.md) | read | Retrieves recent podcast episodes from Crime Junkie Podcast. |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from Crime Junkie Podcast. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Crime Junkie Podcast. |
| [List Taxonomies](actions/list-taxonomies.md) | read | Retrieves taxonomies from Crime Junkie Podcast. |
| [List The Goods](actions/list-the-goods.md) | read | Retrieves entries from The Goods in Crime Junkie Podcast. |
| [Search Content](actions/search-content.md) | read | Searches content in Crime Junkie Podcast. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media](actions/get-media.md) | read | Retrieves a media item from Crime Junkie Podcast. |
| [List Media](actions/list-media.md) | read | Retrieves media from Crime Junkie Podcast. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Author](actions/get-author.md) | read | Retrieves an author from Crime Junkie Podcast. |
| [List Authors](actions/list-authors.md) | read | Retrieves authors from Crime Junkie Podcast. |

