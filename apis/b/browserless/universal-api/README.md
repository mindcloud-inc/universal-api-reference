# <img src="https://images.mindcloud.co/apps/icons/browserless_1774286440330.png" alt="Browserless logo" width="28" height="28"> Browserless: Universal API

Run browser automation and capture content, screenshots, PDFs, and downloads

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/browserless/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.browserless.io
- **Vendor API docs:** https://docs.browserless.io/rest-apis/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Web](actions/search-web.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserless/actions/search-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (12)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Content](actions/get-page-content.md) | read | Retrieves rendered page content from Browserless. |
| [Smart Scrape Url](actions/smart-scrape-url.md) | read | Retrieves structured page data from a URL in Browserless. |

### Downloaded File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file through Browserless browser automation. |

### Exported Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Export Url](actions/export-url.md) | read | Downloads a URL in its native format from Browserless. |

### Function Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Browser Function](actions/run-browser-function.md) | read | Runs custom browser code in Browserless. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Map Site Links](actions/map-site-links.md) | read | Retrieves discovered site links from Browserless. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Pdf](actions/generate-pdf.md) | read | Generates a PDF from a page in Browserless. |

### Performance Audit

| Action | Operation | Description |
| --- | --- | --- |
| [Run Performance Audit](actions/run-performance-audit.md) | read | Retrieves Lighthouse audit results from Browserless. |

### Scrape Result

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Page Data](actions/scrape-page-data.md) | read | Retrieves structured page data from Browserless using selectors. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Screenshot](actions/capture-screenshot.md) | read | Captures a page screenshot in Browserless. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Web](actions/search-web.md) | read | Retrieves web search results from Browserless. |

### Unblocked Page

| Action | Operation | Description |
| --- | --- | --- |
| [Unblock Url](actions/unblock-url.md) | read | Retrieves page content from blocked sites in Browserless. |

