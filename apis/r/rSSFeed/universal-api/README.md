# <img src="https://images.mindcloud.co/apps/icons/r-ssfeed_1776436589471.png" alt="RSS Feed logo" width="28" height="28"> RSS Feed: Universal API

Read and parse RSS 2.0 feeds from a user-supplied feed URL. RSS is a public XML syndication format published by the RSS Advisory Board.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rSSFeed/latest
- **Category:** Website & App Building / CMS
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rssboard.org
- **Vendor API docs:** https://www.rssboard.org/rss-specification

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Feed Items](actions/list-feed-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rSSFeed/actions/list-feed-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Rss Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Feed Items](actions/list-feed-items.md) | read | Retrieves items from the configured RSS feed. |

