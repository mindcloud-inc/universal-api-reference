# <img src="https://images.mindcloud.co/apps/icons/shortio_1773254453145.png" alt="Short.io logo" width="28" height="28"> Short.io: Universal API

Create branded short links and track click analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shortio/latest
- **Category:** Marketing
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://short.io
- **Vendor API docs:** https://developers.short.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Domains](actions/list-domains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortio/actions/list-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a new domain in Short.io. |
| [Get Domain](actions/get-domain.md) | read | Retrieves domain details from Short.io by ID. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Short.io. |

### Domain Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Statistics](actions/get-domain-statistics.md) | read | Retrieves domain statistics from Short.io. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Add Single Tag to Links in Bulk](actions/add-single-tag-to-links-in-bulk.md) | update | Adds a tag to links in bulk in Short.io. |
| [Archive Link](actions/archive-link.md) | update | Archives an existing link in Short.io. |
| [Archive Links in Bulk](actions/archive-links-in-bulk.md) | update | Archives links in bulk in Short.io. |
| [Create Link](actions/create-link.md) | create | Creates a new link in Short.io. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from Short.io. |
| [Delete Links in Bulk](actions/delete-links-in-bulk.md) | delete | Deletes links in bulk from Short.io. |
| [Get Link](actions/get-link.md) | read | Retrieves link details from Short.io by ID. |
| [Get Link by Path](actions/get-link-by-path.md) | read | Retrieves link details from Short.io by path. |
| [List Links](actions/list-links.md) | read | Retrieves links from Short.io. |
| [List Links by Original URL](actions/list-links-by-original-url.md) | read | Finds links in Short.io by original URL. |
| [Unarchive Link](actions/unarchive-link.md) | update | Unarchives an existing link in Short.io. |
| [Unarchive Links in Bulk](actions/unarchive-links-in-bulk.md) | update | Unarchives links in bulk in Short.io. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in Short.io. |

### Link Clicks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Clicks By IDs](actions/get-link-clicks-by-i-ds.md) | read | Retrieves link clicks from Short.io by link IDs. |
| [Get Link Clicks By Paths](actions/get-link-clicks-by-paths.md) | read | Retrieves link clicks from Short.io by paths. |

### Link Region

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Regions](actions/get-link-regions.md) | read | Retrieves link regions from Short.io. |

### Link Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Statistics](actions/get-link-statistics.md) | read | Retrieves link statistics from Short.io. |

