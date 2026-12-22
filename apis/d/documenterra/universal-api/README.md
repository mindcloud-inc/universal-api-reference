# <img src="https://images.mindcloud.co/apps/icons/group_1781722946868.png" alt="Documenterra logo" width="28" height="28"> Documenterra: Universal API

Create corporate knowledge bases, documentation sites, API docs, and technical documentation portals in Documenterra with collaborative editing, publishing, and REST API automation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documenterra/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://documenterra.ru/
- **Vendor API docs:** https://docs.documenterra.ru/articles/rukovodstvo-polzovatelya-dokumenterry/api-dokumenterry

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documenterra/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a page in Documenterra. |
| [Delete Multiple Pages](actions/delete-multiple-pages.md) | delete | Deletes multiple pages from Documenterra. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Documenterra. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Documenterra. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from a Documenterra project or publication. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Documenterra. |

### Page View Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Views](actions/get-page-views.md) | read | Retrieves page view reports from Documenterra. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project or publication from Documenterra. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects and publications from Documenterra. |

### Project User

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Access Users](actions/list-project-access-users.md) | read | Retrieves users with project access from Documenterra. |

### Search Query Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Queries](actions/get-search-queries.md) | read | Retrieves search query reports from Documenterra. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Portal](actions/search-portal.md) | read | Finds portal content in Documenterra. |

### Tree Element

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tree Element](actions/delete-tree-element.md) | delete | Deletes an existing page tree element from Documenterra. |
| [Get Multiple Tree Elements](actions/get-multiple-tree-elements.md) | read | Retrieves page tree elements from Documenterra. |
| [Get Tree Element](actions/get-tree-element.md) | read | Retrieves a page tree element from Documenterra. |
| [List Child Tree Elements](actions/list-child-tree-elements.md) | read | Retrieves child page tree elements from Documenterra. |
| [Update Tree Element](actions/update-tree-element.md) | update | Updates an existing page tree element in Documenterra. |

### Tree Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tree Folder](actions/create-tree-folder.md) | create | Creates a page tree folder in Documenterra. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List User Profiles](actions/list-user-profiles.md) | read | Retrieves user profiles from Documenterra. |

