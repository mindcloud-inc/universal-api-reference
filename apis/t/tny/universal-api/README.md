# <img src="https://images.mindcloud.co/apps/icons/tny_1775495011170.png" alt="Tny logo" width="28" height="28"> Tny: Universal API

API-first link shortener for creating short links, listing links, and retrieving link analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tny/latest
- **Category:** Marketing
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tny.dev
- **Vendor API docs:** https://www.tny.dev/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Links](actions/list-links.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tny/actions/list-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (4)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Short Links](actions/bulk-create-short-links.md) | create | Creates multiple shortened links in Tny. |
| [Create Short Link](actions/create-short-link.md) | create | Creates a shortened link in Tny. |
| [Get Link Analytics](actions/get-link-analytics.md) | read | Retrieves analytics for a short link from Tny. |
| [List Links](actions/list-links.md) | read | Retrieves short links from Tny. |

