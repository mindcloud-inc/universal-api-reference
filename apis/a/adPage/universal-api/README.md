# <img src="https://images.mindcloud.co/apps/icons/64e872fc32280818ec06932a-ad-page-favicon-1-svg_1774963440652.png" alt="AdPage logo" width="28" height="28"> AdPage: Universal API

Create landing pages, popups, and route leads with AdPage

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/adPage/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.adpage.io/
- **Vendor API docs:** https://whitelabel.adpage.io/api/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Agency](actions/get-agency.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adPage/actions/get-agency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agency](actions/get-agency.md) | read | Retrieves the current agency from AdPage. |
| [Search Agencies](actions/search-agencies.md) | read | Finds agencies in AdPage by name. |

### Section Category Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [List Section Categories](actions/list-section-categories.md) | read | Retrieves section categories from AdPage. |

