# <img src="https://images.mindcloud.co/apps/icons/screenshot-one_1773781879523.png" alt="ScreenshotOne logo" width="28" height="28"> ScreenshotOne: Universal API

Generate screenshots, PDFs, animations, and webpage metadata with ScreenshotOne

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/screenshotOne/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://screenshotone.com
- **Vendor API docs:** https://screenshotone.com/docs/getting-started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenshotOne/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Page Content](actions/extract-page-content.md) | read |  |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read |  |

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Open Graph Metadata](actions/extract-open-graph-metadata.md) | read |  |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Generate PDF](actions/generate-pdf.md) | read |  |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Selector Screenshot](actions/capture-selector-screenshot.md) | read |  |
| [Render HTML](actions/render-html.md) | read |  |
| [Render Markdown](actions/render-markdown.md) | read |  |
| [Take Full-Page Screenshot](actions/take-full-page-screenshot.md) | read |  |
| [Take Screenshot](actions/take-screenshot.md) | read |  |

### Stored Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Store Rendered Asset](actions/store-rendered-asset.md) | read |  |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read |  |

