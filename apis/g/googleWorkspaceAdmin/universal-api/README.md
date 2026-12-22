# <img src="https://images.mindcloud.co/apps/icons/hi-view-solutions-google-workspace-reseller_1774462610176.png" alt="Google Workspace Admin logo" width="28" height="28"> Google Workspace Admin: Universal API

Google Workspace Admin SDK scaffold for user directory automation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleWorkspaceAdmin/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workspace.google.com/
- **Vendor API docs:** https://developers.google.com/workspace/admin/directory/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleWorkspaceAdmin/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customer": "my_customer"
  }
}'
```

## Actions (26)

### Group Members

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Member](actions/add-group-member.md) | create | Adds a member to a Google Workspace Admin group. |
| [Check Group Membership](actions/check-group-membership.md) | read | Checks whether a user belongs to a group in Google Workspace Admin. |
| [Get Group Member](actions/get-group-member.md) | read | Retrieves a member from a Google Workspace Admin group. |
| [List Group Members](actions/list-group-members.md) | read | Retrieves members from a Google Workspace Admin group. |
| [Remove Group Member](actions/remove-group-member.md) | delete | Removes a member from a Google Workspace Admin group. |
| [Update Group Member](actions/update-group-member.md) | update | Updates a member in a Google Workspace Admin group. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Google Workspace Admin. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Google Workspace Admin. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Google Workspace Admin. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Google Workspace Admin. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Google Workspace Admin. |

### Org Units

| Action | Operation | Description |
| --- | --- | --- |
| [Add Organizational Unit](actions/add-organizational-unit.md) | create | Creates an organizational unit in Google Workspace Admin. |
| [Get Organizational Unit](actions/get-organizational-unit.md) | read | Retrieves an organizational unit from Google Workspace Admin. |
| [List Organizational Units](actions/list-organizational-units.md) | read | Retrieves organizational units from Google Workspace Admin. |
| [Remove Organizational Unit](actions/remove-organizational-unit.md) | delete | Deletes an organizational unit from Google Workspace Admin. |
| [Update Organizational Unit](actions/update-organizational-unit.md) | update | Updates an organizational unit in Google Workspace Admin. |

### User Aliases

| Action | Operation | Description |
| --- | --- | --- |
| [Add User Alias](actions/add-user-alias.md) | create | Adds a user alias in Google Workspace Admin. |
| [List User Aliases](actions/list-user-aliases.md) | read | Retrieves a user's aliases from Google Workspace Admin. |
| [Remove User Alias](actions/remove-user-alias.md) | delete | Deletes a user alias from Google Workspace Admin. |

### User Photos

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Photo](actions/get-user-photo.md) | read | Retrieves a user's photo from Google Workspace Admin. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Google Workspace Admin. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Google Workspace Admin. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Google Workspace Admin. |
| [List Users](actions/list-users.md) | read | Retrieves users from Google Workspace Admin. |
| [Undelete User](actions/undelete-user.md) | update | Restores a deleted user in Google Workspace Admin. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Google Workspace Admin. |

