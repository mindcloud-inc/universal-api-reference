# <img src="https://images.mindcloud.co/apps/icons/share-file-mobile_1773755719844.png" alt="ShareFile logo" width="28" height="28"> ShareFile: Universal API

ShareFile integration for managing files, folders, shares, users, groups, accounts, zones, and sessions via the ShareFile API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shareFile/latest
- **Category:** Content & Files / Storage
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sharefile.com/
- **Vendor API docs:** https://api.sharefile.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Session](actions/get-session.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |
| [Get Current Account](actions/get-current-account.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Item](actions/delete-item.md) | delete |  |
| [Get Home Folder for Current User](actions/get-home-folder-for-current-user.md) | read |  |
| [Get Item](actions/get-item.md) | read |  |
| [List Item Children](actions/list-item-children.md) | read |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read |  |

### Share

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Share](actions/delete-share.md) | delete |  |
| [Get Share](actions/get-share.md) | read |  |
| [List Shares](actions/list-shares.md) | read |  |
| [Send Share](actions/send-share.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client User](actions/create-client-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

### Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zone](actions/get-zone.md) | read |  |
| [List Zones](actions/list-zones.md) | read |  |

