# <img src="https://images.mindcloud.co/apps/icons/qlik_1776715282461.png" alt="Qlik logo" width="28" height="28"> Qlik: Universal API

Connect to Qlik Cloud tenant REST APIs to manage apps, spaces, users, groups, items, collections, reloads, and operational content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qlik/latest
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.qlik.com
- **Vendor API docs:** https://qlik.dev/apis/rest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qlik/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Copy App](actions/copy-app.md) | create | Creates a copy of an app in Qlik. |
| [Create App](actions/create-app.md) | create | Creates a new app in Qlik. |
| [Get App](actions/get-app.md) | read | Retrieves an app from your Qlik tenant. |
| [Update App](actions/update-app.md) | update | Updates an existing app in Qlik. |

### App Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export App](actions/export-app.md) | read | Exports an existing app from Qlik. |

### App Lineage

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Lineage](actions/get-app-lineage.md) | read | Retrieves lineage data for an app in Qlik. |

### App Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Metadata](actions/get-app-metadata.md) | read | Retrieves metadata for an app in Qlik. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Qlik. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from your Qlik tenant. |
| [Get Favorites Collection](actions/get-favorites-collection.md) | read | Retrieves the favorites collection from Qlik. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from your Qlik tenant. |
| [List Item Collections](actions/list-item-collections.md) | read | Retrieves the collections for an item in Qlik. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in Qlik. |

### Collection Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item To Collection](actions/add-item-to-collection.md) | create | Adds an item to a collection in Qlik. |
| [List Collection Items](actions/list-collection-items.md) | read | Retrieves items from a collection in Qlik. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Groups](actions/filter-groups.md) | read | Finds groups in Qlik by advanced filter query. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from your Qlik tenant. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from your Qlik tenant. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves an item from your Qlik tenant. |
| [List Items](actions/list-items.md) | read | Retrieves items from your Qlik tenant. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Qlik. |

### Published Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Published Items](actions/list-published-items.md) | read | Retrieves published copies of an item in Qlik. |

### Reload

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Reload](actions/cancel-reload.md) | update | Cancels an existing reload in Qlik. |
| [Get Reload](actions/get-reload.md) | read | Retrieves a reload from your Qlik tenant. |
| [List Reloads](actions/list-reloads.md) | read | Retrieves reloads from your Qlik tenant. |
| [Trigger App Reload](actions/trigger-app-reload.md) | create | Triggers an app reload in Qlik. |

### Reload Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Reload Tasks](actions/list-reload-tasks.md) | read | Retrieves reload tasks from your Qlik tenant. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create | Creates a new space in your Qlik tenant. |
| [Get Space](actions/get-space.md) | read | Retrieves a space from your Qlik tenant. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from your Qlik tenant. |
| [Update Space Properties](actions/update-space-properties.md) | update | Updates an existing space's properties in Qlik. |

### Space Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Space Member](actions/assign-space-member.md) | create | Assigns a user or group to a space in Qlik. |
| [List Space Assignments](actions/list-space-assignments.md) | read | Retrieves assignments for a space in Qlik. |
| [Update Space Assignment](actions/update-space-assignment.md) | update | Updates an existing space assignment in Qlik. |

### Space Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Types](actions/list-space-types.md) | read | Retrieves available space types from your Qlik tenant. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Count Users](actions/count-users.md) | read | Retrieves the user count for your Qlik tenant. |
| [Filter Users](actions/filter-users.md) | read | Finds users in Qlik by advanced filter query. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Qlik. |
| [Get User](actions/get-user.md) | read | Retrieves a user from your Qlik tenant. |
| [List Users](actions/list-users.md) | read | Retrieves users from your Qlik tenant. |

