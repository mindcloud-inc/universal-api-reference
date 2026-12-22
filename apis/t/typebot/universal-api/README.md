# <img src="https://images.mindcloud.co/apps/icons/images-2_1773785339681.png" alt="Typebot logo" width="28" height="28"> Typebot: Universal API

Manage workspaces, folders, typebots, and team members

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typebot/latest
- **Category:** Communication / Team Messaging
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://typebot.io
- **Vendor API docs:** https://docs.typebot.io/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typebot/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Typebot](actions/create-typebot.md) | create |  |
| [Delete Typebot](actions/delete-typebot.md) | delete |  |
| [Get Published Typebot](actions/get-published-typebot.md) | read |  |
| [Get Result](actions/get-result.md) | read |  |
| [Get Result Transcript](actions/get-result-transcript.md) | read |  |
| [Get Results Stats](actions/get-results-stats.md) | read |  |
| [Get Typebot](actions/get-typebot.md) | read |  |
| [Import Typebot](actions/import-typebot.md) | create |  |
| [List Result Logs](actions/list-result-logs.md) | read |  |
| [List Results](actions/list-results.md) | read |  |
| [List Typebots](actions/list-typebots.md) | read |  |
| [Publish Typebot](actions/publish-typebot.md) | update |  |
| [Unpublish Typebot](actions/unpublish-typebot.md) | update |  |
| [Update Typebot](actions/update-typebot.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Members](actions/list-workspace-members.md) | read |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

