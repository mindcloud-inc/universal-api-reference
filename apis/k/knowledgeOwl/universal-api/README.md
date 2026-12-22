# <img src="https://images.mindcloud.co/apps/icons/knowledge-owl_1774982247205.png" alt="KnowledgeOwl logo" width="28" height="28"> KnowledgeOwl: Universal API

KnowledgeOwl through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/knowledgeOwl/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.knowledgeowl.com
- **Vendor API docs:** https://support.knowledgeowl.com/help/use-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/knowledgeOwl/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [Delete Category](actions/delete-category.md) | delete |  |
| [Get Category](actions/get-category.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |
| [Update Category](actions/update-category.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create |  |
| [Delete File](actions/delete-file.md) | delete |  |
| [Get File](actions/get-file.md) | read |  |
| [List Files](actions/list-files.md) | read |  |
| [Replace File Contents](actions/replace-file-contents.md) | update |  |
| [Update File](actions/update-file.md) | update |  |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create |  |
| [Delete Article](actions/delete-article.md) | delete |  |
| [Get Article](actions/get-article.md) | read |  |
| [List Articles](actions/list-articles.md) | read |  |
| [Update Article](actions/update-article.md) | update |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reader](actions/create-reader.md) | create |  |
| [Delete Reader](actions/delete-reader.md) | delete |  |
| [Get Reader](actions/get-reader.md) | read |  |
| [List Readers](actions/list-readers.md) | read |  |
| [Update Reader](actions/update-reader.md) | update |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create |  |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete |  |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read |  |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read |  |
| [Update Webhook Subscription](actions/update-webhook-subscription.md) | update |  |

