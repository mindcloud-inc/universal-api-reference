# <img src="https://images.mindcloud.co/apps/icons/frontegg_1776198582339.png" alt="Frontegg logo" width="28" height="28"> Frontegg: Universal API

Manage authentication, users, and identity settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/frontegg/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://frontegg.com
- **Vendor API docs:** https://developers.frontegg.com/ciam/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Identity Management Configuration](actions/get-identity-management-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-identity-management-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Roles To Group](actions/add-roles-to-group.md) | update | Adds roles to a user group in Frontegg. |
| [Add Users To Group](actions/add-users-to-group.md) | update | Adds users to a user group in Frontegg. |
| [Create Group](actions/create-group.md) | create | Creates a new user group in Frontegg. |
| [List Groups](actions/list-groups.md) | read | Finds user groups for a Frontegg account. |
| [Update Group](actions/update-group.md) | update | Updates an existing user group in Frontegg. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Invite For User](actions/create-account-invite-for-user.md) | create | Creates an account invitation for a user in Frontegg. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Captcha Policy](actions/get-captcha-policy.md) | read | Retrieves the CAPTCHA policy from Frontegg. |
| [Get Domain Restrictions](actions/get-domain-restrictions.md) | read | Retrieves domain restrictions for a Frontegg account. |
| [Get Environment Token](actions/get-environment-token.md) | create | Retrieves a management token for your Frontegg environment. |
| [Get Identity Management Configuration](actions/get-identity-management-configuration.md) | read | Retrieves identity management configuration from Frontegg. |
| [Get MFA Configuration](actions/get-mfa-configuration.md) | read | Retrieves MFA configuration for your Frontegg environment. |
| [Update Identity Management Configuration](actions/update-identity-management-configuration.md) | update | Updates identity management configuration in Frontegg. |
| [Update MFA Configuration](actions/update-mfa-configuration.md) | update | Updates MFA configuration for your Frontegg environment. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Permission](actions/create-permission.md) | create | Creates a new permission in Frontegg. |
| [List Permissions](actions/list-permissions.md) | read | Finds permissions in your Frontegg environment. |
| [Set Permission Roles](actions/set-permission-roles.md) | update | Updates the roles assigned to a permission in Frontegg. |
| [Update Permission](actions/update-permission.md) | update | Updates an existing permission in Frontegg. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in Frontegg. |
| [List Roles](actions/list-roles.md) | read | Finds roles in your Frontegg environment. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tenant](actions/create-tenant.md) | create | Creates a new account in Frontegg. |
| [Get Tenant](actions/get-tenant.md) | read | Retrieves an account in Frontegg by ID. |
| [List Tenants](actions/list-tenants.md) | read | Finds accounts in your Frontegg environment. |
| [Update Tenant](actions/update-tenant.md) | update | Updates an existing account in Frontegg. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Tenant](actions/add-user-to-tenant.md) | update | Adds a user to an account in Frontegg. |
| [Create User](actions/create-user.md) | create | Creates a new user in Frontegg. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Frontegg. |
| [Disable User Account (Tenant)](actions/disable-user-account-tenant.md) | update | Disables a user for an account in Frontegg. |
| [Enable User Account (Tenant)](actions/enable-user-account-tenant.md) | update | Enables a user for an account in Frontegg. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Frontegg by ID. |
| [List Users](actions/list-users.md) | read | Finds users in your Frontegg environment. |
| [Lock User](actions/lock-user.md) | update | Updates a user's lock status in Frontegg. |
| [Move Users Between Tenants](actions/move-users-between-tenants.md) | update | Moves users between accounts in Frontegg. |
| [Unlock User](actions/unlock-user.md) | update | Unlocks a locked user in Frontegg. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Frontegg. |
| [Verify User](actions/verify-user.md) | update | Marks a user as verified in Frontegg. |

