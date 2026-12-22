# <img src="https://images.mindcloud.co/apps/icons/generate-bannerscom_1774878402915.png" alt="GenerateBanners.com logo" width="28" height="28"> GenerateBanners.com: Universal API

Generate banners, render images, and manage templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/generateBannerscom/latest
- **Category:** Marketing
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.generatebanners.com
- **Vendor API docs:** https://www.generatebanners.com/documentation/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/generateBannerscom/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves metadata for one GenerateBanners.com template. |
| [Get Template Signed URL](actions/get-template-signed-url.md) | read | Retrieves a signed render URL for a GenerateBanners.com template. |
| [List Templates](actions/list-templates.md) | read | Retrieves metadata for all GenerateBanners.com templates. |
| [Render Template](actions/render-template.md) | read | Retrieves a rendered image from a GenerateBanners.com template. |

