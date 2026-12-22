# <img src="https://images.mindcloud.co/apps/icons/help-docs_1776114242982.png" alt="HelpDocs logo" width="28" height="28"> HelpDocs: Universal API

Create, organize, and analyze your knowledge base content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/helpDocs/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.helpdocs.io/
- **Vendor API docs:** https://apidocs.helpdocs.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Articles](actions/list-articles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpDocs/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates a new article in HelpDocs. |
| [Delete Article](actions/delete-article.md) | delete | Deletes an existing article from HelpDocs. |
| [Get Article](actions/get-article.md) | read | Retrieves an article from HelpDocs. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from HelpDocs. |
| [Update Article](actions/update-article.md) | update | Updates an existing article in HelpDocs. |

### Article Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article Feedback](actions/get-article-feedback.md) | read | Retrieves article feedback from HelpDocs. |

### Article Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Articles](actions/search-articles.md) | read | Finds articles in HelpDocs by search query. |

### Article Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article Versions](actions/get-article-versions.md) | read | Retrieves article versions from HelpDocs. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in HelpDocs. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from HelpDocs. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from HelpDocs. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from HelpDocs. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in HelpDocs. |

### Chatbot Source Page

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Chatbot Source Page](actions/generate-chatbot-source-page.md) | read | Generates a chatbot source page from HelpDocs. |

### Clip

| Action | Operation | Description |
| --- | --- | --- |
| [Create Clip](actions/create-clip.md) | create | Creates a new clip in HelpDocs. |
| [Delete Clip](actions/delete-clip.md) | delete | Deletes an existing clip from HelpDocs. |
| [Get Clip](actions/get-clip.md) | read | Retrieves a clip from HelpDocs. |
| [Update Clip](actions/update-clip.md) | update | Updates an existing clip in HelpDocs. |

### Permission Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in HelpDocs. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from HelpDocs. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from HelpDocs. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in HelpDocs. |

### Search Term

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Terms](actions/get-search-terms.md) | read | Retrieves search terms from HelpDocs. |

### Time Series Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregate Time Series Data](actions/get-aggregate-time-series-data.md) | read | Retrieves aggregate time series data from HelpDocs. |

### Top Article

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Articles](actions/get-top-articles.md) | read | Retrieves top articles from HelpDocs. |

