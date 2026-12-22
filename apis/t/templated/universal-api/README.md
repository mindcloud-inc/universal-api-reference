# <img src="https://images.mindcloud.co/apps/icons/favicon_1774376427501.png" alt="Templated logo" width="28" height="28"> Templated: Universal API

Generate images, videos, and PDFs from dynamic templates with Templated's API-first editor.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/templated/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://templated.io/
- **Vendor API docs:** https://templated.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templated/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Templated. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Templated. |
| [List Folders](actions/list-folders.md) | read | Retrieves all folder records from Templated. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Templated. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves detailed account information from Templated. |

### Render

| Action | Operation | Description |
| --- | --- | --- |
| [Create Render](actions/create-render.md) | create | Creates a new render in Templated. |
| [Delete Render](actions/delete-render.md) | delete | Deletes an existing render from Templated. |
| [Duplicate Render](actions/duplicate-render.md) | create | Duplicates an existing render in Templated. |
| [List Renders](actions/list-renders.md) | read | Retrieves all render records from Templated. |
| [List Template Renders](actions/list-template-renders.md) | read | Retrieves renders for a template in Templated. |
| [Merge Renders](actions/merge-renders.md) | create | Merges existing renders together in Templated. |
| [Retrieve Render](actions/retrieve-render.md) | read | Retrieves detailed render information from Templated. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Template](actions/clone-template.md) | create | Clones an existing template in Templated. |
| [Create Template](actions/create-template.md) | create | Creates a new template in Templated. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Templated. |
| [Duplicate Template](actions/duplicate-template.md) | create | Duplicates an existing template in Templated. |
| [List Folder Templates](actions/list-folder-templates.md) | read | Retrieves templates in a folder from Templated. |
| [List Template Layers](actions/list-template-layers.md) | read | Retrieves layers for a template in Templated. |
| [List Template Pages](actions/list-template-pages.md) | read | Retrieves pages for a template in Templated. |
| [List Templates](actions/list-templates.md) | read | Retrieves all template records from Templated. |
| [Move Template to Folder](actions/move-template-to-folder.md) | update | Moves a template to a folder in Templated. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Templated. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Gallery Templates](actions/list-gallery-templates.md) | read | Retrieves gallery template records from Templated. |
| [Retrieve Template](actions/retrieve-template.md) | read | Retrieves detailed template information from Templated. |

