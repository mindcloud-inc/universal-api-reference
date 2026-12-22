# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1775240177695.png" alt="FileCloud logo" width="28" height="28"> FileCloud: Universal API

Enterprise file storage and content management with SCIM-based user and group provisioning.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fileCloud/latest
- **Category:** Content & Files / Storage
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.filecloud.com
- **Vendor API docs:** https://fcapi-v1.filecloud.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Resource Types](actions/list-resource-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/list-resource-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in FileCloud. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from FileCloud. |
| [Get Group by ID](actions/get-group-by-id.md) | read | Retrieves a group from FileCloud by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from FileCloud. |
| [Update Group](actions/update-group.md) | update | Replaces an existing group in FileCloud. |

### Resource Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Type by Name](actions/get-resource-type-by-name.md) | read | Retrieves a resource type from FileCloud by name. |
| [List Resource Types](actions/list-resource-types.md) | read | Retrieves resource types from FileCloud. |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [List Schemas](actions/list-schemas.md) | read | Retrieves schemas from FileCloud. |

### Service Provider Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Provider Configuration](actions/get-service-provider-configuration.md) | read | Retrieves service provider configuration from FileCloud. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User by ID](actions/get-user-by-id.md) | read | Retrieves a user from FileCloud by ID. |
| [List Users](actions/list-users.md) | read | Retrieves users from FileCloud. |
| [Patch User](actions/patch-user.md) | update | Partially updates an existing user in FileCloud. |
| [Update User](actions/update-user.md) | update | Replaces an existing user in FileCloud. |

