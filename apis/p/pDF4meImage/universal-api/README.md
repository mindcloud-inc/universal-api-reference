# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1777581886285.png" alt="PDF4me Image logo" width="28" height="28"> PDF4me Image: Universal API

Process images with PDF4me to extract metadata and text, resize, crop, compress, flip, and convert image files.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDF4meImage/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dev.pdf4me.com/
- **Vendor API docs:** https://docs.pdf4me.com/power-automate/getting-started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Image Metadata](actions/get-image-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/get-image-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docContent": "string",
    "docName": "Ava Chen"
  }
}'
```

## Actions (2)

### Barcode Result

| Action | Operation | Description |
| --- | --- | --- |
| [Read Barcode from Image](actions/read-barcode-from-image.md) | read | Retrieves barcode data from an image in PDF4me Image. |

### Image File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image Metadata](actions/get-image-metadata.md) | read | Retrieves metadata for an image in PDF4me Image. |

