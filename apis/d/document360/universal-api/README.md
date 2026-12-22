# <img src="https://images.mindcloud.co/apps/icons/document360_1774379094380.png" alt="Document360 logo" width="28" height="28"> Document360: Universal API

Manage knowledge base articles, categories, readers, and teams

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/document360/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://document360.com
- **Vendor API docs:** https://apidocs.document360.com/apidocs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Project Versions](actions/list-project-versions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-project-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create |  |
| [Fork Article](actions/fork-article.md) | update |  |
| [Get Article](actions/get-article.md) | read |  |
| [Get Article by URL](actions/get-article-by-url.md) | read |  |
| [Get Article by Version](actions/get-article-by-version.md) | read |  |
| [List Articles in Project Version](actions/list-articles-in-project-version.md) | read |  |
| [Publish Article](actions/publish-article.md) | update |  |
| [Update Article](actions/update-article.md) | update |  |

### Article Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Article Versions](actions/list-article-versions.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [Fork Category Page](actions/fork-category-page.md) | update |  |
| [Get Category](actions/get-category.md) | read |  |
| [List Categories in Project Version](actions/list-categories-in-project-version.md) | read |  |
| [Publish Category](actions/publish-category.md) | update |  |
| [Update Category](actions/update-category.md) | update |  |
| [Update Category Type](actions/update-category-type.md) | update |  |

### Category Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category Page](actions/get-category-page.md) | read |  |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Update Category Page Content](actions/update-category-page-content.md) | update |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document by URL Path](actions/get-document-by-url-path.md) | read |  |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Version Languages](actions/list-version-languages.md) | read |  |

### Project Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Versions](actions/list-project-versions.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Articles in Project Version](actions/search-articles-in-project-version.md) | read |  |

### Translation Status

| Action | Operation | Description |
| --- | --- | --- |
| [Search Articles by Translation Status](actions/search-articles-by-translation-status.md) | read |  |

### Workflow Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Statuses](actions/list-workflow-statuses.md) | read |  |

