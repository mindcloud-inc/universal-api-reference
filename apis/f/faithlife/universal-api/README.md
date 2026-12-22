# <img src="https://images.mindcloud.co/apps/icons/faithlife_1775682627765.png" alt="Faithlife logo" width="28" height="28"> Faithlife: Universal API

Build communities, groups, and church engagement experiences on the Faithlife platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/faithlife/latest
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://faithlife.com/
- **Vendor API docs:** https://developer.faithlife.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faithlife/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Newsfeed](actions/get-group-newsfeed.md) | read | Retrieves a group's newsfeed from Faithlife. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Faithlife. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Faithlife. |
| [List Groups For User](actions/list-groups-for-user.md) | read | Retrieves a user's groups from Faithlife. |
| [Search Groups](actions/search-groups.md) | read | Finds groups in Faithlife. |

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Users To Group](actions/invite-users-to-group.md) | create | Creates invites for a group in Faithlife. |
| [List Group Invites](actions/list-group-invites.md) | read | Retrieves a group's invites from Faithlife. |
| [List My Invites](actions/list-my-invites.md) | read | Retrieves the current user's invites from Faithlife. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Invite To Group](actions/accept-invite-to-group.md) | create | Accepts a group invite in Faithlife. |
| [Delete Membership](actions/delete-membership.md) | delete | Deletes a group membership from Faithlife. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Faithlife. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Faithlife. |
| [Search Users](actions/search-users.md) | read | Finds users in Faithlife. |

