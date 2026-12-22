# <img src="https://images.mindcloud.co/apps/icons/official-entra-icon_1790271818554.png" alt="Microsoft Entra logo" width="28" height="28"> Microsoft Entra: Universal API

Manage Microsoft Entra users, groups, memberships, and directory data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftEntra/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/en-us/security/business/microsoft-entra
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftEntra/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Directory Object

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Memberships](actions/list-group-memberships.md) | read |  |
| [List Group Transitive Memberships](actions/list-group-transitive-memberships.md) | read |  |
| [List User Memberships](actions/list-user-memberships.md) | read |  |
| [List User Owned Objects](actions/list-user-owned-objects.md) | read |  |
| [List User Transitive Memberships](actions/list-user-transitive-memberships.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Group Member](actions/remove-group-member.md) | delete |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get User](actions/get-user.md) | read |  |
| [Get User Manager](actions/get-user-manager.md) | read |  |
| [List User Direct Reports](actions/list-user-direct-reports.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Remove User Manager](actions/remove-user-manager.md) | delete |  |
| [Set User Manager](actions/set-user-manager.md) | update |  |
| [Update User](actions/update-user.md) | update |  |

