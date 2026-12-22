# <img src="https://images.mindcloud.co/apps/icons/jottacloud_1774987274472.png" alt="Jottacloud logo" width="28" height="28"> Jottacloud: Universal API

Jottacloud is a cloud storage and backup service. This Stage 1 draft is currently anchored to Jottacloud's verified identity/session surface and uses the official OpenID Connect userinfo endpoint for initial auth validation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jottacloud/latest
- **Category:** Content & Files / Storage
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jottacloud.com/
- **Vendor API docs:** https://docs.jottacloud.com/en/collections/178055-our-command-line-tool

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Userinfo](actions/get-userinfo.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jottacloud/actions/get-userinfo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Root](actions/get-account-root.md) | read |  |
| [Get Archive Mount](actions/get-archive-mount.md) | read |  |
| [Get Jotta Device Root](actions/get-jotta-device-root.md) | read |  |
| [Get Sync Mount](actions/get-sync-mount.md) | read |  |

### Public Share

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Public Share](actions/disable-public-share.md) | delete |  |
| [Enable Public Share](actions/enable-public-share.md) | create |  |
| [Get Share Info](actions/get-share-info.md) | read |  |

### Storage Path

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Path](actions/copy-path.md) | create |  |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Path](actions/delete-path.md) | delete |  |
| [Get Path](actions/get-path.md) | read |  |
| [List Folder](actions/list-folder.md) | read |  |
| [List Revisions](actions/list-revisions.md) | read |  |
| [Move Path](actions/move-path.md) | update |  |
| [Permanently Delete Path](actions/permanently-delete-path.md) | delete |  |
| [Ping Files API](actions/ping-files-api.md) | read |  |
| [Restore Path](actions/restore-path.md) | update |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Userinfo](actions/get-userinfo.md) | read |  |

