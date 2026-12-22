# <img src="https://images.mindcloud.co/apps/icons/product-fruits_1774017275522.png" alt="Product Fruits logo" width="28" height="28"> Product Fruits: Universal API

Track events, manage knowledge bases, and capture user feedback

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productFruits/latest
- **Category:** Support / Customer Success
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://productfruits.com
- **Vendor API docs:** https://help.productfruits.com/en/article/rest-api-authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Knowledge Base Categories](actions/list-knowledge-base-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/list-knowledge-base-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track Event](actions/track-event.md) | create |  |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create |  |

### Knowledge Base Article

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Article Content by Language](actions/delete-article-content-by-language.md) | delete |  |
| [Delete Knowledge Base Article](actions/delete-knowledge-base-article.md) | delete |  |
| [Import Knowledge Base Articles](actions/import-knowledge-base-articles.md) | update |  |
| [List Knowledge Base Articles](actions/list-knowledge-base-articles.md) | read |  |

### Knowledge Base Article Content

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Article Content Version](actions/delete-article-content-version.md) | delete |  |

### Knowledge Base Category

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Knowledge Base Category](actions/delete-knowledge-base-category.md) | delete |  |
| [Get Knowledge Base Category](actions/get-knowledge-base-category.md) | read |  |
| [Import Knowledge Base Categories](actions/import-knowledge-base-categories.md) | update |  |
| [List Knowledge Base Categories](actions/list-knowledge-base-categories.md) | read |  |
| [Update Knowledge Base Category](actions/update-knowledge-base-category.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete |  |
| [Identify User](actions/identify-user.md) | update |  |

