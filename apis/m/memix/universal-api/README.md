# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1776820713283.png" alt="Memix logo" width="28" height="28"> Memix: Universal API

Search templates and generate memes, GIFs, and previews

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/memix/latest
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.memix.com
- **Vendor API docs:** https://api.memix.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate GIF Memix](actions/generate-gif-memix.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memix/actions/generate-gif-memix/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template_slug": "string"
  }
}'
```

## Actions (17)

### Memix Gif

| Action | Operation | Description |
| --- | --- | --- |
| [Generate GIF Memix](actions/generate-gif-memix.md) | read | Retrieves a generated GIF from Memix. |

### Memix Jpeg

| Action | Operation | Description |
| --- | --- | --- |
| [Generate JPEG Memix](actions/generate-jpeg-memix.md) | read | Retrieves a generated JPEG from Memix. |

### Memix Mp4

| Action | Operation | Description |
| --- | --- | --- |
| [Generate MP4 Memix](actions/generate-mp4-memix.md) | read | Retrieves a generated MP4 from Memix. |

### Memix Preview Gif

| Action | Operation | Description |
| --- | --- | --- |
| [Preview GIF Memix](actions/preview-gif-memix.md) | read | Retrieves a GIF preview from Memix. |

### Memix Preview Jpeg

| Action | Operation | Description |
| --- | --- | --- |
| [Preview JPEG Memix](actions/preview-jpeg-memix.md) | read | Retrieves a JPEG preview from Memix. |

### Memix Preview Mp4

| Action | Operation | Description |
| --- | --- | --- |
| [Preview MP4 Memix](actions/preview-mp4-memix.md) | read | Retrieves an MP4 preview from Memix. |

### Memix Preview Webp

| Action | Operation | Description |
| --- | --- | --- |
| [Preview WebP Memix](actions/preview-web-p-memix.md) | read | Retrieves a WebP preview from Memix. |

### Memix Webp

| Action | Operation | Description |
| --- | --- | --- |
| [Generate WebP Memix](actions/generate-web-p-memix.md) | read | Retrieves a generated WebP from Memix. |

### Referral Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Referrals Status](actions/get-referrals-status.md) | read | Retrieves current referral status from Memix. |

### Subscription Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Status](actions/get-subscription-status.md) | read | Retrieves current subscription status from Memix. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Templates](actions/get-all-templates.md) | read | Retrieves all available templates from Memix. |
| [Get Template Details](actions/get-template-details.md) | read | Retrieves full template details from Memix. |
| [Search Curated Templates](actions/search-curated-templates.md) | read | Finds curated templates in Memix search. |
| [Search Templates By Image URL](actions/search-templates-by-image-url.md) | read | Finds templates in Memix by image URL. |
| [Search Templates By Query](actions/search-templates-by-query.md) | read | Finds templates in Memix by query. |
| [Search Templates By Text](actions/search-templates-by-text.md) | read | Finds templates in Memix by text. |

### Template Shortcut

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Shortcuts](actions/get-template-shortcuts.md) | read | Retrieves available template shortcuts from Memix. |

