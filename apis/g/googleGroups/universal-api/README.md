# <img src="https://images.mindcloud.co/apps/icons/google-groups_1774468383627.png" alt="Google Groups logo" width="28" height="28"> Google Groups: Universal API

Manage Google Groups, memberships, aliases, and group settings in Google Workspace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleGroups/latest
- **Category:** Communication / Team Messaging
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://groups.google.com
- **Vendor API docs:** https://developers.google.com/workspace/admin/directory/v1/guides/manage-groups

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleGroups/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Group Alias](actions/delete-group-alias.md) | delete | Deletes a group alias from Google Groups. |
| [List Group Aliases](actions/list-group-aliases.md) | read | Retrieves aliases for a group from Google Groups. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Google Groups. |
| [Create Group Alias](actions/create-group-alias.md) | create | Creates a group alias in Google Groups. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Google Groups. |
| [Get Group](actions/get-group.md) | read | Retrieves a Google Group by key. |
| [Get Group Settings](actions/get-group-settings.md) | read | Retrieves settings for a group in Google Groups. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Google Groups for a domain or user. |
| [Patch Group](actions/patch-group.md) | update | Updates an existing group in Google Groups. |
| [Update Group](actions/update-group.md) | update | Replaces an existing group in Google Groups. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Member](actions/add-group-member.md) | create | Adds a member to a group in Google Groups. |
| [Delete Group Member](actions/delete-group-member.md) | delete | Deletes an existing group member from Google Groups. |
| [Get Group Member](actions/get-group-member.md) | read | Retrieves a group member from Google Groups. |
| [List Group Members](actions/list-group-members.md) | read | Retrieves members of a group from Google Groups. |
| [Patch Group Member](actions/patch-group-member.md) | update | Updates an existing group member in Google Groups. |
| [Update Group Member](actions/update-group-member.md) | update | Replaces an existing group member in Google Groups. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Check Group Membership](actions/check-group-membership.md) | read | Checks whether a member belongs to a group in Google Groups. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Update Group Settings](actions/update-group-settings.md) | update | Replaces group settings in Google Groups. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Patch Group Settings](actions/patch-group-settings.md) | update | Updates group settings in Google Groups. |

