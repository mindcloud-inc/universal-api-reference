# <img src="https://images.mindcloud.co/apps/icons/wafrow_1775769313016.png" alt="Wafrow logo" width="28" height="28"> Wafrow: Universal API

Generate personalized campaign images, email creatives, and dynamic visual variants from Wafrow templates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wafrow/latest
- **Category:** Marketing
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wafrow.com/
- **Vendor API docs:** https://wafrow.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wafrow/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Save Variant](actions/save-variant.md) | create | Creates a saved personalization variant in Wafrow. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Variant Image](actions/get-variant-image.md) | read | Retrieves a rendered variant image from Wafrow. |
| [Pre-render Image](actions/pre-render-image.md) | create | Creates a pre-rendered image or PDF in Wafrow. |
| [Pre-render Image From Webhook](actions/pre-render-image-from-webhook.md) | create | Creates a pre-rendered image or PDF in Wafrow from webhook input. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves current user details from Wafrow. |

