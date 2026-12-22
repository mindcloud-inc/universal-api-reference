# <img src="https://images.mindcloud.co/apps/icons/t-hehill_1776449355225.png" alt="THE HILL logo" width="28" height="28"> THE HILL: Universal API

Read The Hill news, posts, pages, and media

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tHEHILL/latest
- **Category:** Website & App Building / CMS
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://thehill.com/
- **Vendor API docs:** https://developer.wordpress.org/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Category](actions/get-category.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tHEHILL/actions/get-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (30)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alert posts from The Hill. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves content categories from The Hill. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a specific category from The Hill. |

### City Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List City Tags](actions/list-city-tags.md) | read | Retrieves city tags from The Hill. |

### Company Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Tags](actions/list-company-tags.md) | read | Retrieves company tags from The Hill. |

### Country Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Country Tags](actions/list-country-tags.md) | read | Retrieves country tags from The Hill. |

### Email Newsletters

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Newsletters](actions/list-email-newsletters.md) | read | Retrieves email newsletters from The Hill. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves event posts from The Hill. |

### Events Facts Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Events Facts Tags](actions/list-events-facts-tags.md) | read | Retrieves events facts tags from The Hill. |

### Feed Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Feed Posts](actions/list-feed-posts.md) | read | Retrieves feed posts from The Hill. |

### Future America Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Future America Posts](actions/list-future-america-posts.md) | read | Retrieves Future America posts from The Hill. |

### Galleries

| Action | Operation | Description |
| --- | --- | --- |
| [List Galleries](actions/list-galleries.md) | read | Retrieves gallery posts from The Hill. |

### Hilltv Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List HillTV Posts](actions/list-hilltv-posts.md) | read | Retrieves HillTV posts from The Hill. |

### Link Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Link Posts](actions/list-link-posts.md) | read | Retrieves link posts from The Hill. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media](actions/get-media.md) | read | Retrieves a specific media item from The Hill. |
| [List Media](actions/list-media.md) | read | Retrieves media items from The Hill. |

### Navigation

| Action | Operation | Description |
| --- | --- | --- |
| [List Navigation](actions/list-navigation.md) | read | Retrieves navigation items from The Hill. |

### Newsletter Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Newsletter Posts](actions/list-newsletter-posts.md) | read | Retrieves newsletter posts from The Hill. |

### Nota

| Action | Operation | Description |
| --- | --- | --- |
| [List Nota](actions/list-nota.md) | read | Retrieves Nota posts from The Hill. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a specific page from The Hill. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [List Pages](actions/list-pages.md) | read | Retrieves published pages from The Hill. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post](actions/get-post.md) | read | Retrieves a specific post from The Hill. |

### Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Posts](actions/list-posts.md) | read | Retrieves published posts from The Hill. |

### Rss Feed

| Action | Operation | Description |
| --- | --- | --- |
| [RSS Feed](actions/rss-feed.md) | read | Retrieves The Hill's news RSS feed. |

### Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search Content](actions/search-content.md) | read | Finds content in The Hill by search query. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves content statuses from The Hill. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from The Hill. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves content tags from The Hill. |

### Vertical Posts

| Action | Operation | Description |
| --- | --- | --- |
| [List Vertical Posts](actions/list-vertical-posts.md) | read | Retrieves vertical posts from The Hill. |

### Videos

| Action | Operation | Description |
| --- | --- | --- |
| [List Videos](actions/list-videos.md) | read | Retrieves video posts from The Hill. |

