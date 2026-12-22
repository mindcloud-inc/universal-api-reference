# <img src="https://images.mindcloud.co/apps/icons/mallabe_1773930074653.png" alt="Mallabe logo" width="28" height="28"> Mallabe: Universal API

Process images, upload files, inspect websites, convert currencies, and parse user agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mallabe/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mallabe.com
- **Vendor API docs:** https://rapidapi.com/mallabe1/api/mallabe

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Image Metadata](actions/get-image-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-image-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (8)

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Currency](actions/convert-currency.md) | read | Retrieves a currency conversion from Mallabe. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Mallabe for hosting. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Compress Image](actions/compress-image.md) | create | Creates a compressed image in Mallabe. |
| [Get Image Metadata](actions/get-image-metadata.md) | read | Retrieves metadata for an image from Mallabe. |
| [Resize Image](actions/resize-image.md) | create | Creates a resized image in Mallabe. |

### User Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Parse User Agent](actions/parse-user-agent.md) | read | Retrieves parsed user agent details from Mallabe. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Status](actions/get-website-status.md) | read | Retrieves website status details from Mallabe. |
| [Get Website Thumbnail](actions/get-website-thumbnail.md) | read | Retrieves a website thumbnail from Mallabe. |

