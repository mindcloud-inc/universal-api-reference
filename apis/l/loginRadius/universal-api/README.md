# <img src="https://images.mindcloud.co/apps/icons/login-radius_1775064856038.png" alt="LoginRadius logo" width="28" height="28"> LoginRadius: Universal API

Manage customer identities, authentication, and access security

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loginRadius/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.loginradius.com
- **Vendor API docs:** https://www.loginradius.com/docs/api/openapi/customer-identity-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Server Time](actions/get-server-time.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/get-server-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Invalidate Access Token](actions/invalidate-access-token.md) | delete | Invalidates an access token in LoginRadius. |

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Login With Credentials](actions/login-with-credentials.md) | create | Creates a LoginRadius access token from user credentials. |
| [Retrieve Access Token Information](actions/retrieve-access-token-information.md) | read | Retrieves access token details from LoginRadius. |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Account by Email](actions/delete-account-by-email.md) | delete | Deletes an existing account from LoginRadius by email. |
| [Delete Account by UID](actions/delete-account-by-uid.md) | delete | Deletes an existing account from LoginRadius by UID. |
| [Retrieve Account](actions/retrieve-account.md) | read | Retrieves an account from LoginRadius by email, username, or phone. |
| [Retrieve Account by UID](actions/retrieve-account-by-uid.md) | read | Retrieves an account from LoginRadius by UID. |

### Account Deletion Request

| Action | Operation | Description |
| --- | --- | --- |
| [Send User Deletion Email](actions/send-user-deletion-email.md) | delete | Sends a user deletion email from LoginRadius. |

### Backup Codes

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Backup Codes](actions/generate-backup-codes.md) | read | Retrieves MFA backup codes from LoginRadius. |
| [Reset Backup Codes](actions/reset-backup-codes.md) | update | Resets MFA backup codes in LoginRadius. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in LoginRadius. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organization records from a LoginRadius tenant. |
| [Retrieve Organization Details](actions/retrieve-organization-details.md) | read | Retrieves organization details from your LoginRadius tenant. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Connection](actions/create-organization-connection.md) | create | Creates a new organization connection in LoginRadius. |
| [List Organization Connections](actions/list-organization-connections.md) | read | Retrieves organization connection records from LoginRadius. |

### Custom Object

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Custom Object by ID](actions/delete-custom-object-by-id.md) | delete | Deletes an existing custom object from LoginRadius by ID. |
| [Query Custom Objects](actions/query-custom-objects.md) | read | Retrieves custom object records from LoginRadius by query. |

### Email Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Email Availability](actions/check-email-availability.md) | read | Checks whether an email is available in LoginRadius. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | update | Verifies an email address in LoginRadius. |

### Mfa Login

| Action | Operation | Description |
| --- | --- | --- |
| [MFA Login](actions/mfa-login.md) | read | Creates a LoginRadius access token with MFA. |

### Mfa Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve MFA Settings](actions/retrieve-mfa-settings.md) | read | Retrieves MFA account settings from LoginRadius. |

### Password

| Action | Operation | Description |
| --- | --- | --- |
| [Update Password](actions/update-password.md) | update | Updates an existing password in LoginRadius. |

### Password Recovery

| Action | Operation | Description |
| --- | --- | --- |
| [Forgot Password](actions/forgot-password.md) | update | Sends a password reset request in LoginRadius. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Change Phone Number](actions/change-phone-number.md) | update | Updates a phone number in LoginRadius. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Roles by UID](actions/retrieve-roles-by-uid.md) | read | Retrieves assigned roles from LoginRadius by UID. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Roles in Organization](actions/assign-roles-in-organization.md) | update | Updates a user's organization roles in LoginRadius. |
| [Create Role](actions/create-role.md) | create | Creates a new role in LoginRadius. |
| [List Roles](actions/list-roles.md) | read | Retrieves available role records from LoginRadius. |
| [Retrieve Role by ID](actions/retrieve-role-by-id.md) | read | Retrieves a role from LoginRadius by ID. |

### Server Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Server Time](actions/get-server-time.md) | read | Retrieves current server time from LoginRadius. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Active Session](actions/retrieve-active-session.md) | read | Retrieves an active session from LoginRadius by access token. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Object](actions/create-custom-object.md) | create | Creates a new custom object in LoginRadius. |
| [Retrieve Custom Objects](actions/retrieve-custom-objects.md) | read | Retrieves custom object records from LoginRadius. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List User Profiles](actions/list-user-profiles.md) | read | Retrieves user profiles from LoginRadius by page. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email](actions/add-email.md) | create | Adds an email address to a LoginRadius account. |
| [Create Account](actions/create-account.md) | create | Creates a new account in LoginRadius. |
| [Resend Verification Email](actions/resend-verification-email.md) | update | Resends an email verification message from LoginRadius. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user profile from LoginRadius. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Configuration](actions/create-webhook-configuration.md) | create | Creates a new webhook configuration in LoginRadius. |
| [List Webhook Configurations](actions/list-webhook-configurations.md) | read | Retrieves webhook configurations from your LoginRadius tenant. |

