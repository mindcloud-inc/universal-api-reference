# <img src="https://images.mindcloud.co/apps/icons/dubble_1775150291343.png" alt="Dubble logo" width="28" height="28"> Dubble: Universal API

Manage Dubble guides, collections, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dubble/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dubble.so
- **Vendor API docs:** https://dubble.readme.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Collections](actions/list-collections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dubble/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Dubble. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes an existing collection from Dubble. |
| [List Collections](actions/list-collections.md) | read | Retrieves a list of collections from Dubble. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in Dubble. |

### Guide

| Action | Operation | Description |
| --- | --- | --- |
| [Add Guide to Collection](actions/add-guide-to-collection.md) | update | Adds a guide to a collection in Dubble. |
| [Get Guide](actions/get-guide.md) | read | Retrieves details for a guide from Dubble. |
| [List Guides](actions/list-guides.md) | read | Retrieves a list of guides from Dubble. |
| [Remove Guide from Collection](actions/remove-guide-from-collection.md) | delete | Removes a guide from a collection in Dubble. |
| [Update Guide](actions/update-guide.md) | update | Updates an existing guide in Dubble. |

### Guidehtml

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guide as HTML](actions/get-guide-as-html.md) | read | Retrieves a guide as HTML from Dubble. |

### Guidemarkdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guide as Markdown](actions/get-guide-as-markdown.md) | read | Retrieves a guide as Markdown from Dubble. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Dubble. |
| [Create Webhook for Collection](actions/create-webhook-for-collection.md) | create | Creates a new webhook for a collection in Dubble. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Dubble. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Dubble. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Dubble. |

