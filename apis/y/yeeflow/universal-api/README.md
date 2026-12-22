# <img src="https://images.mindcloud.co/apps/icons/64e86b028c74f4adb9c90e79-webclip-256x256_1774979958051.png" alt="Yeeflow logo" width="28" height="28"> Yeeflow: Universal API

Yeeflow is a no-code workflow automation and work management platform with APIs for users, departments, locations, groups, positions, workflows, service portal, files, agents, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yeeflow/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.yeeflow.com
- **Vendor API docs:** https://developer.yeeflow.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Departments](actions/list-departments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yeeflow/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create |  |
| [Delete Department](actions/delete-department.md) | delete |  |
| [List Departments](actions/list-departments.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Users To Group](actions/add-users-to-group.md) | update |  |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Remove Users From Group](actions/remove-users-from-group.md) | update |  |
| [Update Group](actions/update-group.md) | update |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [Delete Location](actions/delete-location.md) | delete |  |
| [Get Location](actions/get-location.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Positions

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Users To Position](actions/assign-users-to-position.md) | update |  |
| [Create Position](actions/create-position.md) | create |  |
| [Delete Position](actions/delete-position.md) | delete |  |
| [Get Position Assignments](actions/get-position-assignments.md) | read |  |
| [List Positions](actions/list-positions.md) | read |  |
| [Remove Users From Position](actions/remove-users-from-position.md) | update |  |
| [Update Position](actions/update-position.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Pending Tasks](actions/list-pending-tasks.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Disable User](actions/disable-user.md) | update |  |
| [Enable User](actions/enable-user.md) | update |  |
| [Get User](actions/get-user.md) | read |  |
| [Get User By Account ID](actions/get-user-by-account-id.md) | read |  |
| [List Group Users](actions/list-group-users.md) | read |  |
| [Search Users](actions/search-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Delegation](actions/create-delegation.md) | create |  |
| [Delete Delegation](actions/delete-delegation.md) | delete |  |
| [Disable Delegation](actions/disable-delegation.md) | update |  |
| [Enable Delegation](actions/enable-delegation.md) | update |  |
| [Get Delegation](actions/get-delegation.md) | read |  |
| [List Delegations](actions/list-delegations.md) | read |  |
| [Update Delegation](actions/update-delegation.md) | update |  |

