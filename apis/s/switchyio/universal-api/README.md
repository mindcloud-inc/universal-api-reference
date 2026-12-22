# <img src="https://images.mindcloud.co/apps/icons/switchyio_1774466854276.png" alt="Switchy.io logo" width="28" height="28"> Switchy.io: Universal API

Create branded links, manage smart pages, and track clicks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/switchyio/latest
- **Category:** Marketing
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://switchy.io
- **Vendor API docs:** https://developers.switchy.io/docs/overview/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count Workspaces](actions/count-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/switchyio/actions/count-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from Switchy.io by name and owner ID. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Switchy.io. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from Switchy.io by ID. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Switchy.io. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Links](actions/bulk-delete-links.md) | delete | Deletes existing links from Switchy.io by domain and IDs. |
| [Bulk Update Links](actions/bulk-update-links.md) | update | Updates existing links in Switchy.io by domain and IDs. |
| [Create Link](actions/create-link.md) | create | Creates a new link in Switchy.io. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from Switchy.io by domain and ID. |
| [Get Link](actions/get-link.md) | read | Retrieves a link from Switchy.io by domain and ID. |
| [List Links](actions/list-links.md) | read | Retrieves links from Switchy.io. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in Switchy.io. |

### Link Script

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Script](actions/get-link-script.md) | read | Retrieves a link script from Switchy.io by ID. |
| [List Link Scripts](actions/list-link-scripts.md) | read | Retrieves link scripts from Switchy.io. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pixel](actions/get-pixel.md) | read | Retrieves a pixel from Switchy.io by ID. |
| [List Pixels](actions/list-pixels.md) | read | Retrieves pixels from Switchy.io. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token](actions/get-token.md) | read | Retrieves a token from Switchy.io by UID. |
| [List Tokens](actions/list-tokens.md) | read | Retrieves tokens from Switchy.io. |

### Utm Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Template](actions/get-utm-template.md) | read | Retrieves a UTM template from Switchy.io by ID. |
| [List UTM Templates](actions/list-utm-templates.md) | read | Retrieves UTM templates from Switchy.io. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Count Workspaces](actions/count-workspaces.md) | read | Retrieves the workspace count from Switchy.io. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Switchy.io by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Switchy.io. |

