# <img src="https://images.mindcloud.co/apps/icons/screenly_1774968918600.png" alt="Screenly logo" width="28" height="28"> Screenly: Universal API

Manage digital signs, playlists, assets, and screen health

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/screenly/latest
- **Category:** Website & App Building / CMS
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://screenly.io
- **Vendor API docs:** https://developer.screenly.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenly/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset](actions/create-asset.md) | create | Creates a new asset in Screenly. |
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an existing asset from Screenly. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from Screenly. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from Screenly. |
| [Update Asset](actions/update-asset.md) | update | Updates an existing asset in Screenly. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Screenly. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Screenly. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Screenly. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Screenly. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Screenly. |

### Playlist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Playlist](actions/create-playlist.md) | create | Creates a new playlist in Screenly. |
| [Delete Playlist](actions/delete-playlist.md) | delete | Deletes an existing playlist from Screenly. |
| [Get Playlist](actions/get-playlist.md) | read | Retrieves a playlist from Screenly. |
| [List Playlists](actions/list-playlists.md) | read | Retrieves playlists from Screenly. |
| [Update Playlist](actions/update-playlist.md) | update | Updates an existing playlist in Screenly. |

### Screen

| Action | Operation | Description |
| --- | --- | --- |
| [List Screens](actions/list-screens.md) | read | Retrieves screens from Screenly. |

