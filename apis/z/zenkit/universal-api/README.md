# <img src="https://images.mindcloud.co/apps/icons/zenkit_1773784371126.png" alt="Zenkit logo" width="28" height="28"> Zenkit: Universal API

Manage workspaces, lists, items, users, and comments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zenkit/latest
- **Category:** Productivity / Project Management
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zenkit.com/
- **Vendor API docs:** https://app.zenkit.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create List Entry Comment](actions/create-list-entry-comment.md) | create | Creates a comment on a Zenkit item. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Element To List](actions/add-element-to-list.md) | create | Creates a custom field in a Zenkit list. |
| [Get Elements In List](actions/get-elements-in-list.md) | read | Retrieves custom fields from a Zenkit list. |
| [Update Element In List](actions/update-element-in-list.md) | update | Updates a custom field in a Zenkit list. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create | Creates a new item in Zenkit. |
| [Delete Deprecated Entry](actions/delete-deprecated-entry.md) | delete | Deletes a deprecated item from Zenkit. |
| [Filter Entries](actions/filter-entries.md) | read | Retrieves filtered items from a Zenkit list. |
| [Get Entry](actions/get-entry.md) | read | Retrieves an item from Zenkit. |
| [Get Filtered Entries For List View](actions/get-filtered-entries-for-list-view.md) | read | Retrieves filtered items for a Zenkit list view. |
| [Search Entries](actions/search-entries.md) | read | Searches for items in Zenkit. |
| [Update Entry](actions/update-entry.md) | update | Updates an existing item in Zenkit. |
| [Update Entry Field](actions/update-entry-field.md) | update | Updates a field on an existing Zenkit item. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Edit List Properties](actions/edit-list-properties.md) | update | Updates an existing list in Zenkit. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Zenkit. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Zenkit. |
| [Get Users For List](actions/get-users-for-list.md) | read | Retrieves users for a Zenkit list. |
| [Get Users For Workspace](actions/get-users-for-workspace.md) | read | Retrieves users for a Zenkit workspace. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Zenkit. |
| [Deprecate Workspace](actions/deprecate-workspace.md) | delete | Deprecates an existing workspace in Zenkit. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Zenkit. |
| [Get Workspaces And Lists](actions/get-workspaces-and-lists.md) | read | Retrieves workspaces and lists from Zenkit. |
| [Update Workspace Details](actions/update-workspace-details.md) | update | Updates an existing workspace in Zenkit. |

