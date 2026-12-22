# <img src="https://images.mindcloud.co/apps/icons/google-search-console-icon-vector-brandlogos_1784123785337.png" alt="Google Search Console logo" width="28" height="28"> Google Search Console: Universal API

Monitor search performance, manage properties and sitemaps, and inspect URLs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleSearchConsole/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://search.google.com/search-console/about
- **Vendor API docs:** https://developers.google.com/webmaster-tools/v1/api_reference_index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Search Analytics Row

| Action | Operation | Description |
| --- | --- | --- |
| [Query Search Analytics](actions/query-search-analytics.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Add Site](actions/add-site.md) | create |  |
| [Delete Site](actions/delete-site.md) | delete |  |
| [Get Site](actions/get-site.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |

### Sitemap

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sitemap](actions/delete-sitemap.md) | delete |  |
| [Get Sitemap](actions/get-sitemap.md) | read |  |
| [List Sitemaps](actions/list-sitemaps.md) | read |  |
| [Submit Sitemap](actions/submit-sitemap.md) | create |  |

### Url Inspector

| Action | Operation | Description |
| --- | --- | --- |
| [Inspect URL](actions/inspect-url.md) | read |  |

