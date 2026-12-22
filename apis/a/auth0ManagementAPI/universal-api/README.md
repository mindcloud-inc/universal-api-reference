# <img src="https://images.mindcloud.co/apps/icons/auth0management-api_1775773481078.png" alt="Auth0 Management logo" width="28" height="28"> Auth0 Management: Universal API

Manage Auth0 users, clients, roles, and organizations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/auth0ManagementAPI/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://auth0.com/
- **Vendor API docs:** https://dev.auth0.com/docs/api/management/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/auth0ManagementAPI/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (31)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Auth0 Management API. |
| [Delete Client](actions/delete-client.md) | delete | Deletes a client from Auth0 Management API. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Auth0 Management API. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Auth0 Management API. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Auth0 Management API. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Organization Connection](actions/delete-organization-connection.md) | delete | Deletes a connection from an organization in Auth0 Management API. |
| [Enable Organization Connection](actions/enable-organization-connection.md) | create | Enables a connection for an organization in Auth0 Management API. |
| [List Organization Connections](actions/list-organization-connections.md) | read | Retrieves enabled connections for an organization in Auth0 Management API. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates an organization in Auth0 Management API. |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an organization from Auth0 Management API. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Auth0 Management API. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Auth0 Management API. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Auth0 Management API. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Role Permissions](actions/list-role-permissions.md) | read | Retrieves permissions assigned to a role in Auth0 Management API. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Assign User Roles](actions/assign-user-roles.md) | update | Assigns roles to a user in Auth0 Management API. |
| [Create Role](actions/create-role.md) | create | Creates a role in Auth0 Management API. |
| [Delete Role](actions/delete-role.md) | delete | Deletes a role from Auth0 Management API. |
| [Get Role](actions/get-role.md) | read | Retrieves a role from Auth0 Management API. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Auth0 Management API. |
| [List User Roles](actions/list-user-roles.md) | read | Retrieves roles assigned to a user in Auth0 Management API. |
| [Remove User Roles](actions/remove-user-roles.md) | delete | Removes roles from a user in Auth0 Management API. |
| [Update Role](actions/update-role.md) | update | Updates an existing role in Auth0 Management API. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Organization Members](actions/add-organization-members.md) | create | Adds members to an organization in Auth0 Management API. |
| [Create User](actions/create-user.md) | create | Creates a user in Auth0 Management API. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Auth0 Management API. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Auth0 Management API. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves members of an organization in Auth0 Management API. |
| [List Role Users](actions/list-role-users.md) | read | Retrieves users assigned to a role in Auth0 Management API. |
| [List Users](actions/list-users.md) | read | Retrieves users from Auth0 Management API. |
| [Remove Organization Members](actions/remove-organization-members.md) | delete | Removes members from an organization in Auth0 Management API. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Auth0 Management API. |

