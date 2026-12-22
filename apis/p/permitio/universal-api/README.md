# <img src="https://images.mindcloud.co/apps/icons/permitio-icon_1775747382600.png" alt="Permit.io logo" width="28" height="28"> Permit.io: Universal API

Manage authorization policies, roles, users, and tenant access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/permitio/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://permit.io
- **Vendor API docs:** https://api.permit.io/scalar

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Key Scope](actions/get-api-key-scope.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/permitio/actions/get-api-key-scope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Api Key Scope

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key Scope](actions/get-api-key-scope.md) | read |  |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Logs](actions/list-audit-logs.md) | read |  |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [List Environments](actions/list-environments.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create |  |
| [Get Resource](actions/get-resource.md) | read |  |
| [List Resources](actions/list-resources.md) | read |  |
| [Update Resource](actions/update-resource.md) | update |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create |  |
| [Get Role](actions/get-role.md) | read |  |
| [List Roles](actions/list-roles.md) | read |  |
| [Update Role](actions/update-role.md) | update |  |

### Role Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Role](actions/assign-role.md) | create |  |
| [List Role Assignments](actions/list-role-assignments.md) | read |  |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tenant](actions/create-tenant.md) | create |  |
| [Get Tenant](actions/get-tenant.md) | read |  |
| [List Tenants](actions/list-tenants.md) | read |  |
| [Update Tenant](actions/update-tenant.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

