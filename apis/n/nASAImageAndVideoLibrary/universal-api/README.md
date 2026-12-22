# <img src="https://images.mindcloud.co/apps/icons/n-asaimage-and-video-library_1777575943284.png" alt="NASA Image and Video Library logo" width="28" height="28"> NASA Image and Video Library: Universal API

Search and retrieve NASA images, videos, audio, and metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nASAImageAndVideoLibrary/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://images.nasa.gov
- **Vendor API docs:** https://images.nasa.gov/docs/images.nasa.gov_api_docs.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Album Contents](actions/get-album-contents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-album-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "albumName": "Ava Chen"
  }
}'
```

## Actions (5)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Album Contents](actions/get-album-contents.md) | read | Retrieves album contents from NASA Image and Video Library. |
| [Get Asset Manifest](actions/get-asset-manifest.md) | read | Retrieves an asset manifest from NASA Image and Video Library. |
| [Get Asset Metadata Location](actions/get-asset-metadata-location.md) | read | Retrieves an asset metadata URL from NASA Image and Video Library. |
| [Get Video Captions Location](actions/get-video-captions-location.md) | read | Retrieves a video captions URL from NASA Image and Video Library. |
| [Search Assets](actions/search-assets.md) | read | Finds assets in NASA Image and Video Library by search criteria. |

