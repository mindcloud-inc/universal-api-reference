# <img src="https://images.mindcloud.co/apps/icons/pabbly-hook_1776706885621.png" alt="Pabbly Hook logo" width="28" height="28"> Pabbly Hook: Universal API

Manage, transform, and monitor webhook delivery

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pabblyHook/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pabbly.com/hook/
- **Vendor API docs:** https://apidocs.pabbly.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Folders](actions/get-all-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblyHook/actions/get-all-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection](actions/create-connection.md) | create |  |
| [Delete Connections](actions/delete-connections.md) | delete |  |
| [Filter Connections](actions/filter-connections.md) | read |  |
| [Get Connection](actions/get-connection.md) | read |  |
| [Move Connection To Folder](actions/move-connection-to-folder.md) | update |  |
| [Update Connection](actions/update-connection.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Events](actions/filter-events.md) | read |  |
| [Retrieve All Events](actions/retrieve-all-events.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [Get All Folders](actions/get-all-folders.md) | read |  |
| [Rename Folder](actions/rename-folder.md) | update |  |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Requests](actions/filter-requests.md) | read |  |
| [Retrieve All Requests](actions/retrieve-all-requests.md) | read |  |

### Transformation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transformation](actions/create-transformation.md) | create |  |
| [Get All Transformations](actions/get-all-transformations.md) | read |  |
| [Get Transformation](actions/get-transformation.md) | read |  |
| [Update Transformation](actions/update-transformation.md) | update |  |

