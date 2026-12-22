# <img src="https://images.mindcloud.co/apps/icons/longreads_1776428055419.png" alt="Longreads logo" width="28" height="28"> Longreads: Universal API

Read Longreads stories, pages, authors, metadata, and recommendations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/longreads/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://longreads.com/
- **Vendor API docs:** https://longreads.com/wp-json/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Category](actions/get-category.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (40)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a Longreads category by ID. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from the Longreads site. |
| [List Categories By Slug](actions/list-categories-by-slug.md) | read | Finds Longreads categories by category slug. |
| [Search Categories](actions/search-categories.md) | read | Finds Longreads categories by search text. |

### Coauthor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coauthor](actions/get-coauthor.md) | read | Retrieves a Longreads coauthor by nicename. |
| [List Coauthors For Post](actions/list-coauthors-for-post.md) | read | Retrieves Longreads coauthors for a specific post. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from the Longreads site. |
| [List Comments For Post](actions/list-comments-for-post.md) | read | Retrieves Longreads comments for a specific post. |
| [Search Comments](actions/search-comments.md) | read | Finds Longreads comments by search text. |

### Guest Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guest Author](actions/get-guest-author.md) | read | Retrieves a Longreads guest author by ID. |
| [List Guest Authors](actions/list-guest-authors.md) | read | Retrieves guest author profiles from Longreads. |
| [Search Guest Authors](actions/search-guest-authors.md) | read | Finds Longreads guest authors by search text. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media](actions/get-media.md) | read | Retrieves a Longreads media item by ID. |
| [List Media](actions/list-media.md) | read | Retrieves media items from the Longreads site. |
| [Search Media](actions/search-media.md) | read | Finds Longreads media items by search text. |

### Oembed Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get OEmbed Metadata](actions/get-oembed-metadata.md) | read | Retrieves Longreads oEmbed metadata for a URL. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a Longreads page by ID. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from the Longreads site. |
| [List Pages By Slug](actions/list-pages-by-slug.md) | read | Finds Longreads pages by page slug. |
| [Search Pages](actions/search-pages.md) | read | Finds Longreads pages by search text. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post](actions/get-post.md) | read | Retrieves a Longreads post by ID. |
| [List Posts](actions/list-posts.md) | read | Retrieves published posts from the Longreads site. |
| [List Posts By Category](actions/list-posts-by-category.md) | read | Retrieves Longreads posts in a specific category. |
| [List Posts By Slug](actions/list-posts-by-slug.md) | read | Finds Longreads posts by post slug. |
| [List Posts By Tag](actions/list-posts-by-tag.md) | read | Retrieves Longreads posts with a specific tag. |
| [List Posts Published After Date](actions/list-posts-published-after-date.md) | read | Retrieves Longreads posts published after a date. |
| [List Posts Published Before Date](actions/list-posts-published-before-date.md) | read | Retrieves Longreads posts published before a date. |
| [Search Posts](actions/search-posts.md) | read | Finds Longreads posts by search text. |

### Post Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post Type](actions/get-post-type.md) | read | Retrieves a post type definition from Longreads. |
| [Get Post Type Index](actions/get-post-type-index.md) | read | Retrieves post type definitions from Longreads. |

### Recommendation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Longreads Recommendations](actions/get-longreads-recommendations.md) | read | Retrieves Longreads article recommendations by topic. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Site Content](actions/search-site-content.md) | read | Finds Longreads site content by search text. |

### Seo Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Yoast Head Metadata](actions/get-yoast-head-metadata.md) | read | Retrieves Longreads Yoast head metadata for a URL. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a Longreads tag by ID. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from the Longreads site. |
| [List Tags By Slug](actions/list-tags-by-slug.md) | read | Finds Longreads tags by tag slug. |
| [Search Tags](actions/search-tags.md) | read | Finds Longreads tags by search text. |

### Taxonomy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Taxonomy](actions/get-taxonomy.md) | read | Retrieves a taxonomy definition from Longreads. |
| [Get Taxonomy Index](actions/get-taxonomy-index.md) | read | Retrieves taxonomy definitions from the Longreads site. |

### Web App Manifest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web App Manifest](actions/get-web-app-manifest.md) | read | Retrieves the Longreads web app manifest. |

