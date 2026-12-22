# <img src="https://images.mindcloud.co/apps/icons/html-css-to-image-icon_1773426019170.png" alt="HTML/CSS to Image app logo" width="28" height="28"> HTML/CSS to Image app: Universal API

Generate images, screenshots, PDFs, and reusable templates from HTML and CSS using the HTML/CSS to Image API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hTMLCSSToImageApp/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://htmlcsstoimage.com
- **Vendor API docs:** https://docs.htmlcsstoimage.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | create |  |
| [Delete Image](actions/delete-image.md) | delete |  |
| [Delete Images Batch](actions/delete-images-batch.md) | delete |  |
| [Get Image](actions/get-image.md) | read |  |
| [Render Template](actions/render-template.md) | create |  |
| [Render Template Version](actions/render-template-version.md) | create |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [List Template Versions](actions/list-template-versions.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Update Template](actions/update-template.md) | update |  |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read |  |

