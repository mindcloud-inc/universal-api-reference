# <img src="https://images.mindcloud.co/apps/icons/data-for-seo_1774043962095.png" alt="DataForSEO logo" width="28" height="28"> DataForSEO: Universal API

Analyze SERPs, keywords, backlinks, and SEO data at scale

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataForSEO/latest
- **Category:** Marketing
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dataforseo.com
- **Vendor API docs:** https://docs.dataforseo.com/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bulk Keyword Difficulty](actions/get-bulk-keyword-difficulty.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForSEO/actions/get-bulk-keyword-difficulty/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keywords[]": [
      "string"
    ]
  }
}'
```

## Actions (16)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Data](actions/get-user-data.md) | read | Retrieves user account data from DataForSEO. |

### Competitor Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Competitor Domains](actions/get-competitor-domains.md) | read | Retrieves competitor domain data from DataForSEO. |

### Domain Intersection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Intersection](actions/get-domain-intersection.md) | read | Retrieves domain intersection data from DataForSEO. |

### Domain Rank Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Rank Overview](actions/get-domain-rank-overview.md) | read | Retrieves domain rank overview data from DataForSEO. |

### Keyword Difficulty

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Keyword Difficulty](actions/get-bulk-keyword-difficulty.md) | read | Retrieves bulk keyword difficulty from DataForSEO. |

### Keyword Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Ideas](actions/get-keyword-ideas.md) | read | Retrieves keyword idea data from DataForSEO. |

### Keyword Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Overview](actions/get-keyword-overview.md) | read | Retrieves keyword overview data from DataForSEO. |

### Organic Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organic Search Results](actions/get-organic-search-results.md) | read | Retrieves organic search results from DataForSEO. |

### Page Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instant Page Analysis](actions/get-instant-page-analysis.md) | read | Retrieves instant page analysis from DataForSEO. |

### Page Intersection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Intersection](actions/get-page-intersection.md) | read | Retrieves page intersection data from DataForSEO. |

### Ranked Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ranked Keywords](actions/get-ranked-keywords.md) | read | Retrieves ranked keyword data from DataForSEO. |

### Relevant Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Relevant Pages](actions/get-relevant-pages.md) | read | Retrieves relevant pages from DataForSEO. |

### Search Volume

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Volume](actions/get-search-volume.md) | read | Retrieves keyword search volume from DataForSEO. |

### Site Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keywords for Site](actions/get-keywords-for-site.md) | read | Retrieves keywords for a site from DataForSEO. |

### Subdomain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subdomains](actions/get-subdomains.md) | read | Retrieves subdomain data from DataForSEO. |

### Traffic Estimation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Traffic Estimation](actions/get-bulk-traffic-estimation.md) | read | Retrieves bulk traffic estimates from DataForSEO. |

