# <img src="https://images.mindcloud.co/apps/icons/1001fx_1775840450244.png" alt="1001fx logo" width="28" height="28"> 1001fx: Universal API

1001fx is a function library for automation platforms, offering tested utilities for data transformation, files, images, dates, geocoding, charts, and other workflow tasks through a single API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fx/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://1001fx.com
- **Vendor API docs:** https://1001fx.com/functions

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fx/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Array

| Action | Operation | Description |
| --- | --- | --- |
| [Convert CSV to Array](actions/convert-csv-to-array.md) | create | Converts a CSV file into an array of objects. |
| [Filter Array](actions/filter-array.md) | read | Filters an array by a comparison operator. |
| [Remove Duplicates](actions/remove-duplicates.md) | read | Removes duplicate items from an array. |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Asset to Base64](actions/convert-asset-to-base64.md) | create | Converts an asset or URL into a base64 string. |
| [Upload Asset](actions/upload-asset.md) | create | Uploads an asset to 1001fx and returns a temporary download URL. |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content](actions/get-content.md) | read | Retrieves structured content from a URL in 1001fx. |

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves your current 1001fx API credit balance. |

### Date Time

| Action | Operation | Description |
| --- | --- | --- |
| [Format Date and Time](actions/format-date-and-time.md) | read | Formats a date and time into a specified output format. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Office Document](actions/convert-office-document.md) | create | Converts an office document into a PDF. |
| [Merge PDFs](actions/merge-pdfs.md) | create | Merges up to three PDFs into one PDF. |
| [Split PDF](actions/split-pdf.md) | create | Splits a PDF into individual pages in a ZIP file. |

### Fake Data

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fake Data](actions/create-fake-data.md) | create | Creates fake test data with 1001fx. |

### Html

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape HTML](actions/scrape-html.md) | read | Retrieves structured content from HTML or a website. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Crop Image](actions/crop-image.md) | create | Crops an image by width, height, and coordinates. |
| [Get Image Metadata](actions/get-image-metadata.md) | read | Retrieves metadata from an image file. |
| [HTML to Image](actions/html-to-image.md) | create | Converts HTML or a URL into an image. |
| [Resize Image](actions/resize-image.md) | create | Resizes an image to specified dimensions. |

### Json

| Action | Operation | Description |
| --- | --- | --- |
| [Get JSON Keys and Values](actions/get-json-keys-and-values.md) | read | Retrieves JSON object keys and values. |
| [Parse String to JSON](actions/parse-string-to-json.md) | create | Parses a string into a JSON object. |
| [Search JSON](actions/search-json.md) | read | Finds matching key-value pairs in a JSON object. |
| [Stringify JSON](actions/stringify-json.md) | create | Converts a JSON object into a string. |
| [Transform JSON](actions/transform-json.md) | create | Transforms JSON into another structure using a template. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Generate QR Code](actions/generate-qr-code.md) | create | Creates a QR code from text. |

### String

| Action | Operation | Description |
| --- | --- | --- |
| [Validate String Format](actions/validate-string-format.md) | read | Validates a string against a supported format. |

