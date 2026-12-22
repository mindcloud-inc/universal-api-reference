# <img src="https://images.mindcloud.co/apps/icons/pastefy_1777038938991.png" alt="Pastefy logo" width="28" height="28"> Pastefy: Universal API

Share, organize, and manage pastes, folders, and code snippets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pastefy/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pastefy.app
- **Vendor API docs:** https://docs.pastefy.app/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create |  |
| [Delete API Key](actions/delete-api-key.md) | delete |  |
| [List API Keys](actions/list-api-keys.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Paste](actions/create-paste.md) | create |  |
| [Delete Paste](actions/delete-paste.md) | delete |  |
| [Get Paste](actions/get-paste.md) | read |  |
| [Get Paste Raw Content](actions/get-paste-raw-content.md) | read |  |
| [List Pastes](actions/list-pastes.md) | read |  |
| [List Starred Pastes](actions/list-starred-pastes.md) | read |  |
| [List Trending Public Pastes](actions/list-trending-public-pastes.md) | read |  |
| [List User Pastes](actions/list-user-pastes.md) | read |  |
| [Star Paste](actions/star-paste.md) | update |  |
| [Unstar Paste](actions/unstar-paste.md) | update |  |
| [Update Paste](actions/update-paste.md) | update |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [List Folders](actions/list-folders.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Overview](actions/get-user-overview.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

