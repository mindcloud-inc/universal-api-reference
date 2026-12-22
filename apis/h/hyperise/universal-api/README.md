# <img src="https://images.mindcloud.co/apps/icons/hyperise_1775059899239.png" alt="Hyperise logo" width="28" height="28"> Hyperise: Universal API

Create personalized images, short links, prospect data, and view tracking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hyperise/latest
- **Category:** Marketing
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hyperise.io
- **Vendor API docs:** https://hyperise.customerly.help/en/collections/4317-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business](actions/create-business.md) | create | Creates a new business in Hyperise. |
| [Delete Business](actions/delete-business.md) | delete | Deletes an existing business from Hyperise. |
| [Get Business](actions/get-business.md) | read | Retrieves a business from Hyperise. |
| [List Businesses](actions/list-businesses.md) | read | Retrieves businesses from Hyperise. |
| [Update Business](actions/update-business.md) | update | Updates an existing business in Hyperise. |

### Enriched Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enriched Prospect Data](actions/get-enriched-prospect-data.md) | read | Retrieves enriched prospect data from Hyperise by email address. |

### Image Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Image Templates](actions/list-image-templates.md) | read | Retrieves image templates from Hyperise. |

### Image View

| Action | Operation | Description |
| --- | --- | --- |
| [List Image Views](actions/list-image-views.md) | read | Retrieves image views for an image template in Hyperise. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a client organization in Hyperise. |

### Short Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Short Link](actions/create-short-link.md) | create | Creates a personalized short link in Hyperise. |
| [List Short Links](actions/list-short-links.md) | read | Retrieves short links from Hyperise. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Hyperise. |

