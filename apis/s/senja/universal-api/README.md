# <img src="https://images.mindcloud.co/apps/icons/senja_1773697271942.png" alt="Senja logo" width="28" height="28"> Senja: Universal API

Collect, manage, and share customer testimonials

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/senja/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://senja.io
- **Vendor API docs:** https://support.senja.io/articles/rest-api-wbnz4

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Testimonials](actions/list-testimonials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/senja/actions/list-testimonials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (3)

### Testimonial

| Action | Operation | Description |
| --- | --- | --- |
| [Create Testimonial](actions/create-testimonial.md) | create | Creates a testimonial in your Senja project. |
| [Get Testimonial](actions/get-testimonial.md) | read | Retrieves a testimonial from Senja by ID. |
| [List Testimonials](actions/list-testimonials.md) | read | Retrieves testimonials from your Senja project. |

