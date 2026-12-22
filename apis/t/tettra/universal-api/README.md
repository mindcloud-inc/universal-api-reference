# <img src="https://images.mindcloud.co/apps/icons/tettra-icon_1774906823552.png" alt="Tettra logo" width="28" height="28"> Tettra: Universal API

Search, create, and manage Tettra knowledge pages and categories

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tettra/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tettra.com
- **Vendor API docs:** https://support.tettra.com/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Pages](actions/search-pages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tettra/actions/search-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Tettra. |

### Category Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Category Items](actions/list-category-items.md) | read | Retrieves category items from Tettra. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Tettra. |
| [Search Pages](actions/search-pages.md) | read | Finds pages in Tettra by search term. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Tettra. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Create Question](actions/create-question.md) | create | Creates a new question in Tettra. |

### Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest New Page](actions/suggest-new-page.md) | create | Creates a new page suggestion in Tettra. |
| [Suggest Page Update](actions/suggest-page-update.md) | create | Creates a page update suggestion in Tettra. |

