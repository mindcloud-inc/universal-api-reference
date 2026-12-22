# <img src="https://images.mindcloud.co/apps/icons/app-follow_1773870271285.png" alt="AppFollow logo" width="28" height="28"> AppFollow: Universal API

Reply to reviews and track ratings, rankings, keywords, and app updates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/appFollow/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://appfollow.io
- **Vendor API docs:** https://docs.api.appfollow.io/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List App Collections](actions/list-app-collections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-app-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Asosearchresult

| Action | Operation | Description |
| --- | --- | --- |
| [Search ASO](actions/search-aso.md) | read | Retrieves ASO search results from AppFollow. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List App Collections](actions/list-app-collections.md) | read | Retrieves app collections from AppFollow. |

### Collectionapp

| Action | Operation | Description |
| --- | --- | --- |
| [List Collection Apps](actions/list-collection-apps.md) | read | Retrieves apps from an AppFollow collection. |

### Featuredreview

| Action | Operation | Description |
| --- | --- | --- |
| [List Featured Reviews](actions/list-featured-reviews.md) | read | Retrieves featured reviews from AppFollow. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [List Keywords](actions/list-keywords.md) | read | Retrieves keyword data from AppFollow. |

### Keywordsuggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Suggestions](actions/get-keyword-suggestions.md) | read | Retrieves keyword suggestions from AppFollow. |

### Ranking

| Action | Operation | Description |
| --- | --- | --- |
| [List Rankings](actions/list-rankings.md) | read | Retrieves app rankings from AppFollow. |

### Ratinghistory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ratings History](actions/get-ratings-history.md) | read | Retrieves ratings history from AppFollow. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Reviews](actions/list-reviews.md) | read | Retrieves filtered app reviews from AppFollow. |

### Reviewratingstat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Rating Stats](actions/get-review-rating-stats.md) | read | Retrieves review rating statistics from AppFollow. |

### Reviewreplycount

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Reply Counts](actions/get-review-reply-counts.md) | read | Retrieves review reply counts from AppFollow. |

### Reviewreplyspeed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Reply Speed](actions/get-review-reply-speed.md) | read | Retrieves review reply speed statistics from AppFollow. |

### Reviewreplystat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Reply Stats](actions/get-review-reply-stats.md) | read | Retrieves review reply statistics from AppFollow. |

### Reviewstat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Stats](actions/get-review-stats.md) | read | Retrieves review statistics from AppFollow. |

### Reviewsummary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Summary](actions/get-review-summary.md) | read | Retrieves a review summary from AppFollow. |

### Topchartentry

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Charts](actions/list-top-charts.md) | read | Retrieves top chart results from AppFollow. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from AppFollow. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Versions](actions/list-versions.md) | read | Retrieves app version changes from AppFollow. |

### Versionnote

| Action | Operation | Description |
| --- | --- | --- |
| [List New Versions](actions/list-new-versions.md) | read | Retrieves new version details from AppFollow. |

