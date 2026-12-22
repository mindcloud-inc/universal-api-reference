# <img src="https://images.mindcloud.co/apps/icons/curator_1775845531445.png" alt="Curator logo" width="28" height="28"> Curator: Universal API

Manage Curator feeds, sources, posts, and custom posts through the Curator REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/curator/latest
- **Category:** Marketing / Social Media
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://curator.io
- **Vendor API docs:** https://curator.io/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Feeds](actions/list-feeds.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-feeds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Ads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ad](actions/create-ad.md) | create | Creates an ad or custom post in Curator. |
| [Delete Ad](actions/delete-ad.md) | delete | Deletes an existing ad or custom post from Curator. |
| [List Ads](actions/list-ads.md) | read | Retrieves ads and custom posts from Curator. |
| [Update Ad](actions/update-ad.md) | update | Updates an existing ad or custom post in Curator. |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feed](actions/create-feed.md) | create | Creates a feed in Curator. |
| [Delete Feed](actions/delete-feed.md) | delete | Deletes an existing feed from Curator. |
| [List Feeds](actions/list-feeds.md) | read | Retrieves feeds from Curator. |
| [Update Feed](actions/update-feed.md) | update | Updates an existing feed in Curator. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a source for a feed in Curator. |
| [Delete Source](actions/delete-source.md) | delete | Deletes an existing source from Curator. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from Curator. |
| [Update Source](actions/update-source.md) | update | Updates an existing source in Curator. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Posts](actions/list-posts.md) | read | Retrieves posts for a feed in Curator. |

