# <img src="https://images.mindcloud.co/apps/icons/workos-icon_1776883969672.png" alt="WorkOS logo" width="28" height="28"> WorkOS: Universal API

WorkOS provides enterprise-ready APIs for user management, organizations, SSO, directory sync, audit logs, RBAC authorization, feature flags, webhooks, Radar risk checks, and related administrative workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workOS/latest
- **Actions:** 60
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workos.com
- **Vendor API docs:** https://workos.com/docs/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (60)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create a password reset token](actions/create-a-password-reset-token.md) | create | Creates a password reset token in your WorkOS environment. |
| [Get a password reset token](actions/get-a-password-reset-token.md) | read | Retrieves a password reset token from your WorkOS environment. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Connection](actions/delete-a-connection.md) | delete | Deletes a connection from your WorkOS environment. |
| [Get a Connection](actions/get-a-connection.md) | read | Retrieves a connection from your WorkOS environment. |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from your WorkOS environment. |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Directory](actions/get-a-directory.md) | read | Retrieves a directory from your WorkOS environment. |
| [List Directories](actions/list-directories.md) | read | Retrieves directories from your WorkOS environment. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send verification email](actions/send-verification-email.md) | create | Sends a verification email in your WorkOS environment. |
| [Verify email](actions/verify-email.md) | create | Verifies an email in your WorkOS environment. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List events](actions/list-events.md) | read | Retrieves events from your WorkOS environment. |

### Feature Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get a feature flag](actions/get-a-feature-flag.md) | read | Retrieves a feature flag from your WorkOS environment. |
| [List feature flags](actions/list-feature-flags.md) | read | Retrieves feature flags from your WorkOS environment. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Directory Group](actions/get-a-directory-group.md) | read | Retrieves a directory group from your WorkOS environment. |
| [List Directory Groups](actions/list-directory-groups.md) | read | Retrieves directory groups from your WorkOS environment. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Get an invitation](actions/get-an-invitation.md) | read | Retrieves an invitation from your WorkOS environment. |
| [List invitations](actions/list-invitations.md) | read | Retrieves invitations from your WorkOS environment. |
| [Resend an invitation](actions/resend-an-invitation.md) | create | Resends an invitation in your WorkOS environment. |
| [Revoke an invitation](actions/revoke-an-invitation.md) | create | Revokes an invitation in your WorkOS environment. |
| [Send an invitation](actions/send-an-invitation.md) | create | Sends an invitation in your WorkOS environment. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Create an organization membership](actions/create-an-organization-membership.md) | create | Creates an organization membership in your WorkOS environment. |
| [Deactivate an organization membership](actions/deactivate-an-organization-membership.md) | update | Deactivates an organization membership in your WorkOS environment. |
| [Delete an organization membership](actions/delete-an-organization-membership.md) | delete | Deletes an organization membership from your WorkOS environment. |
| [Get an organization membership](actions/get-an-organization-membership.md) | read | Retrieves an organization membership from your WorkOS environment. |
| [List organization memberships](actions/list-organization-memberships.md) | read | Retrieves organization memberships from your WorkOS environment. |
| [Reactivate an organization membership](actions/reactivate-an-organization-membership.md) | update | Reactivates an organization membership in your WorkOS environment. |
| [Update an organization membership](actions/update-an-organization-membership.md) | update | Updates an organization membership in your WorkOS environment. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create an Organization](actions/create-an-organization.md) | create | Creates an organization in your WorkOS environment. |
| [Create an Organization Domain](actions/create-an-organization-domain.md) | create | Creates an organization domain in your WorkOS environment. |
| [Delete an Organization Domain](actions/delete-an-organization-domain.md) | delete | Deletes an organization domain from your WorkOS environment. |
| [Get an Organization](actions/get-an-organization.md) | read | Retrieves an organization from your WorkOS environment. |
| [Get an Organization by External ID](actions/get-an-organization-by-external-id.md) | read | Retrieves an organization by external ID from your WorkOS environment. |
| [Get an Organization Domain](actions/get-an-organization-domain.md) | read | Retrieves an organization domain from your WorkOS environment. |
| [Get Audit Log Configuration](actions/get-audit-log-configuration.md) | read | Retrieves audit log configuration from your WorkOS environment. |
| [Get Retention](actions/get-retention.md) | read | Retrieves retention from your WorkOS environment. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your WorkOS environment. |
| [Set Retention](actions/set-retention.md) | update | Sets retention in your WorkOS environment. |
| [Update an Organization](actions/update-an-organization.md) | update | Updates an organization in your WorkOS environment. |
| [Verify an Organization Domain](actions/verify-an-organization-domain.md) | create | Verifies an organization domain in your WorkOS environment. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Check authorization](actions/check-authorization.md) | create | Checks authorization in your WorkOS environment. |
| [Create a permission](actions/create-a-permission.md) | create | Creates a permission in your WorkOS environment. |
| [Get a permission](actions/get-a-permission.md) | read | Retrieves a permission from your WorkOS environment. |
| [List permissions](actions/list-permissions.md) | read | Retrieves permissions from your WorkOS environment. |
| [Update a permission](actions/update-a-permission.md) | update | Updates a permission in your WorkOS environment. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Assign a role](actions/assign-a-role.md) | create | Assigns a role in your WorkOS environment. |
| [List role assignments](actions/list-role-assignments.md) | read | Retrieves role assignments from your WorkOS environment. |
| [Remove a role assignment](actions/remove-a-role-assignment.md) | delete | Removes a role assignment from your WorkOS environment. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [List sessions](actions/list-sessions.md) | read | Retrieves sessions from your WorkOS environment. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create a user](actions/create-a-user.md) | create | Creates a user in your WorkOS environment. |
| [Delete a user](actions/delete-a-user.md) | delete | Deletes a user from your WorkOS environment. |
| [Get a Directory User](actions/get-a-directory-user.md) | read | Retrieves a directory user from your WorkOS environment. |
| [Get a user](actions/get-a-user.md) | read | Retrieves a user from your WorkOS environment. |
| [Get a user by external ID](actions/get-a-user-by-external-id.md) | read | Retrieves a user by external ID from your WorkOS environment. |
| [Get user identities](actions/get-user-identities.md) | read | Retrieves user identities from your WorkOS environment. |
| [List Directory Users](actions/list-directory-users.md) | read | Retrieves directory users from your WorkOS environment. |
| [List users](actions/list-users.md) | read | Retrieves users from your WorkOS environment. |
| [Update a user](actions/update-a-user.md) | update | Updates a user in your WorkOS environment. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Webhook Endpoint](actions/create-a-webhook-endpoint.md) | create | Creates a webhook endpoint in your WorkOS environment. |
| [Delete a Webhook Endpoint](actions/delete-a-webhook-endpoint.md) | delete | Deletes a webhook endpoint from your WorkOS environment. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoints from your WorkOS environment. |
| [Update a Webhook Endpoint](actions/update-a-webhook-endpoint.md) | update | Updates a webhook endpoint in your WorkOS environment. |

