# <img src="https://images.mindcloud.co/apps/icons/dub_1774632757775.png" alt="Dub logo" width="28" height="28"> Dub: Universal API

Create short links and track partner conversions and analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dub/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dub.co
- **Vendor API docs:** https://dub.co/docs/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dub/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Dub. |

### Domain Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Domain Availability](actions/check-domain-availability.md) | read | Checks domain availability in Dub. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Links](actions/bulk-create-links.md) | create | Creates links in Dub in bulk. |
| [Bulk Delete Links](actions/bulk-delete-links.md) | delete | Deletes links from Dub in bulk. |
| [Bulk Update Links](actions/bulk-update-links.md) | update | Updates links in Dub in bulk. |
| [Create Link](actions/create-link.md) | create | Creates a link in Dub. |
| [Delete Link](actions/delete-link.md) | delete | Deletes a link from Dub. |
| [List Links](actions/list-links.md) | read | Retrieves links from Dub. |
| [Retrieve Link](actions/retrieve-link.md) | read | Retrieves a link from Dub. |
| [Update Link](actions/update-link.md) | update | Updates a link in Dub. |
| [Upsert Link](actions/upsert-link.md) | update | Updates or creates a link in Dub by URL. |

### Link Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Links](actions/count-links.md) | read | Retrieves the number of links in Dub. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code for a Dub link. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in Dub. |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Dub. |
| [Update Tag](actions/update-tag.md) | update | Updates a tag in Dub. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves the authenticated user and workspace info from Dub. |

