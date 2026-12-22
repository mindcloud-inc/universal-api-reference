# <img src="https://mindcloud.imgix.net/apps/icons/nuclino_1776198680763.png" alt="Nuclino logo" width="28" height="28"> Nuclino: Universal API

A collaborative knowledge management app for teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nuclino/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nuclino.com/
- **Vendor API docs:** https://help.nuclino.com/d3a29686-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nuclino/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get file](actions/get-file.md) | read | Retrieves a file's details from Nuclino. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create item or collection](actions/create-item-or-collection.md) | create | Creates a new item or collection in Nuclino. |
| [Delete item or collection](actions/delete-item-or-collection.md) | delete | Deletes an existing item or collection from Nuclino. |
| [Get item or collection](actions/get-item-or-collection.md) | read | Retrieves item or collection details from Nuclino. |
| [List items and collections](actions/list-items-and-collections.md) | read | Retrieves items and collections from Nuclino. |
| [Search items and collections](actions/search-items-and-collections.md) | read | Finds items and collections in Nuclino by search query. |
| [Update item or collection](actions/update-item-or-collection.md) | update | Updates an existing item or collection in Nuclino. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get team](actions/get-team.md) | read | Retrieves a team's details from Nuclino. |
| [List teams](actions/list-teams.md) | read | Retrieves a list of teams from Nuclino. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get user](actions/get-user.md) | read | Retrieves a user's details from Nuclino. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get workspace](actions/get-workspace.md) | read | Retrieves a workspace's details from Nuclino. |
| [List workspaces](actions/list-workspaces.md) | read | Retrieves a list of workspaces from Nuclino. |

