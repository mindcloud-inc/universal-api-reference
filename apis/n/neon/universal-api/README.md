# <img src="https://images.mindcloud.co/apps/icons/neon-logomark-square_1776261963139.png" alt="Neon logo" width="28" height="28"> Neon: Universal API

Neon lets you manage serverless Postgres projects, branches, endpoints, organizations, snapshots, and Neon Auth resources through the official Neon API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/neon/latest
- **Category:** IT Operations / Database
- **Actions:** 140
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://neon.tech
- **Vendor API docs:** https://api-docs.neon.tech/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve current user details](actions/get-current-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-current-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (140)

### A Pi Ke Y

| Action | Operation | Description |
| --- | --- | --- |
| [Create API key](actions/create-api-key.md) | create | Creates an API key in Neon. |
| [List API keys](actions/list-api-keys.md) | read | Retrieves API keys from Neon. |
| [Revoke API key](actions/revoke-api-key.md) | delete | Revokes an API key from Neon. |

### A Pp Li Ca Ti On

| Action | Operation | Description |
| --- | --- | --- |
| [Get request authentication details](actions/get-auth-details.md) | read | Retrieves request authentication details from Neon. |

### B Ra Nc H

| Action | Operation | Description |
| --- | --- | --- |
| [Add a OAuth provider](actions/add-branch-neon-auth-oauth-provider.md) | create | Adds an OAuth provider in Neon. |
| [Add domain to redirect_uri whitelist](actions/add-branch-neon-auth-trusted-domain.md) | create | Adds a domain to the redirect URI whitelist in Neon. |
| [Create new auth user](actions/create-branch-neon-auth-new-user.md) | create | Creates an auth user in Neon. |
| [Enable Neon Auth for the branch](actions/create-neon-auth.md) | create | Enables Neon Auth for a branch in Neon. |
| [Create branch](actions/create-project-branch.md) | create | Creates a branch in Neon. |
| [Create anonymized branch](actions/create-project-branch-anonymized.md) | create | Creates an anonymized branch in Neon. |
| [Create snapshot](actions/create-snapshot.md) | create | Creates a snapshot in Neon. |
| [Delete OAuth provider](actions/delete-branch-neon-auth-oauth-provider.md) | delete | Deletes an OAuth provider from Neon. |
| [Delete domain from redirect_uri whitelist](actions/delete-branch-neon-auth-trusted-domain.md) | delete | Deletes a domain from the redirect URI whitelist in Neon. |
| [Delete auth user](actions/delete-branch-neon-auth-user.md) | delete | Deletes an auth user from Neon. |
| [Delete branch](actions/delete-project-branch.md) | delete | Deletes a branch from Neon. |
| [Disables Neon Auth for the branch](actions/disable-neon-auth.md) | delete | Disables Neon Auth for the branch in Neon. |
| [Finalize restore](actions/finalize-restore-branch.md) | create | Finalizes branch restore from snapshot in Neon. |
| [Get anonymized branch status](actions/get-anonymized-branch-status.md) | read | Retrieves anonymized branch status from Neon. |
| [Get masking rules](actions/get-masking-rules.md) | read | Retrieves masking rules from Neon. |
| [Get details of Neon Auth for the branch](actions/get-neon-auth.md) | read | Retrieves Neon Auth details for the branch from Neon. |
| [Get allow localhost](actions/get-neon-auth-allow-localhost.md) | read | Retrieves localhost allow setting from Neon. |
| [Get email and password configuration](actions/get-neon-auth-email-and-password-config.md) | read | Retrieves email and password configuration from Neon. |
| [Get email provider configuration](actions/get-neon-auth-email-provider.md) | read | Retrieves email provider configuration from Neon. |
| [Get all plugin configurations](actions/get-neon-auth-plugin-configs.md) | read | Retrieves Neon Auth plugin configurations from Neon. |
| [Get webhook configuration for Neon Auth](actions/get-neon-auth-webhook-config.md) | read | Retrieves Neon Auth webhook configuration from Neon. |
| [Retrieve branch details](actions/get-project-branch.md) | read | Retrieves branch details from Neon. |
| [Retrieve database schema](actions/get-project-branch-schema.md) | read | Retrieves database schema from Neon. |
| [Compare database schema](actions/get-project-branch-schema-comparison.md) | read | Compares database schemas in Neon. |
| [View backup schedule](actions/get-snapshot-schedule.md) | read | Retrieves backup schedule from Neon. |
| [List OAuth providers for neon auth for a branch](actions/list-branch-neon-auth-oauth-providers.md) | read | Retrieves OAuth providers for the branch from Neon. |
| [List domains in redirect_uri whitelist](actions/list-branch-neon-auth-trusted-domains.md) | read | Retrieves redirect URI whitelist domains from Neon. |
| [List branches](actions/list-project-branches.md) | read | Retrieves branches from Neon. |
| [Restore branch](actions/restore-project-branch.md) | create | Restores branch to a historical state in Neon. |
| [Send test email](actions/send-neon-auth-test-email.md) | create | Sends a test email in Neon. |
| [Set branch as default](actions/set-default-project-branch.md) | create | Sets a branch as default in Neon. |
| [Update backup schedule](actions/set-snapshot-schedule.md) | update | Updates a backup schedule in Neon. |
| [Start anonymization](actions/start-anonymization.md) | create | Starts anonymization for a branch in Neon. |
| [Update OAuth provider](actions/update-branch-neon-auth-oauth-provider.md) | update | Updates an OAuth provider in Neon. |
| [Update masking rules](actions/update-masking-rules.md) | update | Updates masking rules in Neon. |
| [Update allow localhost](actions/update-neon-auth-allow-localhost.md) | update | Updates localhost allow setting in Neon. |
| [Update auth configuration](actions/update-neon-auth-config.md) | update | Updates auth configuration in Neon. |
| [Update email and password configuration](actions/update-neon-auth-email-and-password-config.md) | update | Updates email and password configuration in Neon. |
| [Update email provider configuration](actions/update-neon-auth-email-provider.md) | update | Updates email provider configuration in Neon. |
| [Update magic link plugin configuration](actions/update-neon-auth-magic-link-plugin.md) | update | Updates magic link plugin configuration in Neon. |
| [Update organization plugin configuration](actions/update-neon-auth-organization-plugin.md) | update | Updates organization plugin configuration in Neon. |
| [Update auth user role](actions/update-neon-auth-user-role.md) | update | Updates an auth user role in Neon. |
| [Update webhook configuration for Neon Auth](actions/update-neon-auth-webhook-config.md) | update | Updates Neon Auth webhook configuration in Neon. |
| [Update branch](actions/update-project-branch.md) | update | Updates a branch in Neon. |

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve number of branches](actions/count-project-branches.md) | read | Retrieves the number of branches from Neon. |

### D At Ab As E

| Action | Operation | Description |
| --- | --- | --- |
| [Create Neon Data API](actions/create-project-branch-data-api.md) | create | Creates Neon Data API configuration in Neon. |
| [Create database](actions/create-project-branch-database.md) | create | Creates a database in Neon. |
| [Delete Neon Data API](actions/delete-project-branch-data-api.md) | delete | Deletes Neon Data API configuration from Neon. |
| [Delete database](actions/delete-project-branch-database.md) | delete | Deletes a database from Neon. |
| [Get Neon Data API](actions/get-project-branch-data-api.md) | read | Retrieves Neon Data API configuration from Neon. |
| [Retrieve database details](actions/get-project-branch-database.md) | read | Retrieves database details from Neon. |
| [List databases](actions/list-project-branch-databases.md) | read | Retrieves databases from Neon. |
| [Update Neon Data API](actions/update-project-branch-data-api.md) | update | Updates Neon Data API configuration in Neon. |
| [Update database](actions/update-project-branch-database.md) | update | Updates a database in Neon. |

### E Nd Po In T

| Action | Operation | Description |
| --- | --- | --- |
| [Assign or update VPC endpoint](actions/assign-organization-vpc-endpoint.md) | create | Assigns or updates VPC endpoint in Neon. |
| [Create compute endpoint](actions/create-project-endpoint.md) | create | Creates a compute endpoint in Neon. |
| [Delete VPC endpoint](actions/delete-organization-vpc-endpoint.md) | delete | Deletes a VPC endpoint from Neon. |
| [Delete compute endpoint](actions/delete-project-endpoint.md) | delete | Deletes a compute endpoint from Neon. |
| [Retrieve VPC endpoint details](actions/get-organization-vpc-endpoint-details.md) | read | Retrieves VPC endpoint details from Neon. |
| [Retrieve compute endpoint details](actions/get-project-endpoint.md) | read | Retrieves compute endpoint details from Neon. |
| [List VPC endpoints](actions/list-organization-vpc-endpoints.md) | read | Retrieves VPC endpoints from Neon. |
| [List VPC endpoints across all regions](actions/list-organization-vpc-endpoints-all-regions.md) | read | Retrieves VPC endpoints across all regions from Neon. |
| [List branch endpoints](actions/list-project-branch-endpoints.md) | read | Retrieves branch endpoints from Neon. |
| [List compute endpoints](actions/list-project-endpoints.md) | read | Retrieves compute endpoints from Neon. |
| [Restart compute endpoint](actions/restart-project-endpoint.md) | create | Restarts compute endpoint in Neon. |
| [Start compute endpoint](actions/start-project-endpoint.md) | create | Starts compute endpoint in Neon. |
| [Suspend compute endpoint](actions/suspend-project-endpoint.md) | create | Suspends compute endpoint in Neon. |
| [Update compute endpoint](actions/update-project-endpoint.md) | update | Updates a compute endpoint in Neon. |

### I Nv It At Io N

| Action | Operation | Description |
| --- | --- | --- |
| [Create organization invitations](actions/create-organization-invitations.md) | create | Creates organization invitations in Neon. |
| [Retrieve organization invitation details](actions/get-organization-invitations.md) | read | Retrieves organization invitations from Neon. |

### J Ob

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve operation details](actions/get-project-operation.md) | read | Retrieves operation details from Neon. |
| [List operations](actions/list-project-operations.md) | read | Retrieves operations from Neon. |

### L Oc At Io N

| Action | Operation | Description |
| --- | --- | --- |
| [List supported regions](actions/get-active-regions.md) | read | Retrieves supported regions from Neon. |

### M Em Be Rs Hi P

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve organization member details](actions/get-organization-member.md) | read | Retrieves organization member details from Neon. |
| [Retrieve organization members details](actions/get-organization-members.md) | read | Retrieves organization members from Neon. |
| [Remove member from the organization](actions/remove-organization-member.md) | delete | Removes organization member from Neon. |
| [Update role for organization member](actions/update-organization-member.md) | update | Updates a role for organization member in Neon. |

### M Et Ri C

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve account consumption metrics (legacy plans)](actions/get-consumption-history-per-account.md) | read |  |

### O Rg An Iz At Io N

| Action | Operation | Description |
| --- | --- | --- |
| [Create organization API key](actions/create-org-api-key.md) | create | Creates a organization API key in Neon. |
| [Retrieve current user organizations list](actions/get-current-user-organizations.md) | read | Retrieves organizations for the current user from Neon. |
| [Retrieve organization details](actions/get-organization.md) | read | Retrieves organization details from Neon. |
| [List organization API keys](actions/list-org-api-keys.md) | read | Retrieves organization API keys from Neon. |
| [Revoke organization API key](actions/revoke-org-api-key.md) | delete | Revokes a organization API key from Neon. |
| [Transfer projects between organizations](actions/transfer-projects-from-org-to-org.md) | create | Transfers projects between organizations in Neon. |

### P Er Mi Ss Io N

| Action | Operation | Description |
| --- | --- | --- |
| [Grant project access](actions/grant-permission-to-project.md) | create | Grants project access in Neon. |
| [List project access](actions/list-project-permissions.md) | read | Retrieves project access from Neon. |
| [Revoke project access](actions/revoke-permission-from-project.md) | delete | Revokes a project access from Neon. |

### P Ro Je Ct

| Action | Operation | Description |
| --- | --- | --- |
| [Accept a project transfer request](actions/accept-project-transfer-request.md) | update | Accepts a project transfer request in Neon. |
| [Add domain to redirect_uri whitelist](actions/add-neon-auth-domain-to-redirect-uri-whitelist.md) | create | Adds trusted redirect URI domain in Neon. |
| [Add a OAuth provider](actions/add-neon-auth-oauth-provider.md) | create | Adds an OAuth provider in Neon. |
| [Add JWKS URL](actions/add-project-jwks.md) | create | Adds a JWKS URL to a project in Neon. |
| [Set VPC endpoint restriction](actions/assign-project-vpc-endpoint.md) | create | Sets a VPC endpoint restriction in Neon. |
| [Create Neon Auth integration](actions/create-neon-auth-integration.md) | create | Creates Neon Auth integration in Neon. |
| [Create new auth user](actions/create-neon-auth-new-user.md) | create | Creates an auth user in Neon. |
| [Create Auth Provider SDK keys](actions/create-neon-auth-provider-sdk-keys.md) | create | Creates auth provider SDK keys in Neon. |
| [Create project](actions/create-project.md) | create | Creates a project in Neon. |
| [Create a project transfer request](actions/create-project-transfer-request.md) | create | Creates a project transfer request in Neon. |
| [Delete domain from redirect_uri whitelist](actions/delete-neon-auth-domain-from-redirect-uri-whitelist.md) | delete | Deletes trusted redirect URI domain from Neon. |
| [Delete integration with auth provider](actions/delete-neon-auth-integration.md) | delete | Deletes an auth provider integration from Neon. |
| [Delete OAuth provider](actions/delete-neon-auth-oauth-provider.md) | delete | Deletes an OAuth provider from Neon. |
| [Delete auth user](actions/delete-neon-auth-user.md) | delete | Deletes an auth user from Neon. |
| [Delete project](actions/delete-project.md) | delete | Deletes a project from Neon. |
| [Delete JWKS URL](actions/delete-project-jwks.md) | delete | Deletes a JWKS URL from a project in Neon. |
| [Delete VPC endpoint restriction](actions/delete-project-vpc-endpoint.md) | delete | Deletes a VPC endpoint restriction from Neon. |
| [Delete snapshot](actions/delete-snapshot.md) | delete | Deletes a snapshot from Neon. |
| [Return available shared preload libraries](actions/get-available-preload-libraries.md) | read | Retrieves available shared preload libraries from Neon. |
| [Retrieve connection URI](actions/get-connection-uri.md) | read | Retrieves a connection URI from Neon. |
| [Retrieve project consumption metrics (legacy plans)](actions/get-consumption-history-per-project.md) | read | Retrieves project consumption metrics from Neon. |
| [Retrieve project consumption metrics](actions/get-consumption-history-per-project-v2.md) | read | Retrieves project consumption metrics from Neon. |
| [Get email server configuration](actions/get-neon-auth-email-server.md) | read | Retrieves email server configuration from Neon. |
| [Retrieve project details](actions/get-project.md) | read | Retrieves project details from Neon. |
| [Get advisor issues](actions/get-project-advisor-security-issues.md) | read | Retrieves advisor issues for a project from Neon. |
| [List JWKS URLs](actions/get-project-jwks.md) | read | Retrieves JWKS URLs for a project from Neon. |
| [Lists active integrations with auth providers](actions/list-neon-auth-integrations.md) | read | Retrieves active integrations with auth providers from Neon. |
| [List OAuth providers](actions/list-neon-auth-oauth-providers.md) | read | Retrieves OAuth providers from Neon. |
| [List domains in redirect_uri whitelist](actions/list-neon-auth-redirect-uri-whitelist-domains.md) | read | Retrieves trusted redirect URI domains from Neon. |
| [List VPC endpoint restrictions](actions/list-project-vpc-endpoints.md) | read | Retrieves VPC endpoint restrictions from Neon. |
| [List projects](actions/list-projects.md) | read | Retrieves projects from Neon. |
| [List shared projects](actions/list-shared-projects.md) | read | Retrieves shared projects from Neon. |
| [List project snapshots](actions/list-snapshots.md) | read | Retrieves project snapshots from Neon. |
| [Recover a deleted project](actions/recover-project.md) | create | Recovers a deleted project in Neon. |
| [Restore a deleted project](actions/restore-project.md) | create |  |
| [Restore snapshot](actions/restore-snapshot.md) | create | Restores snapshot in Neon. |
| [Transfer Neon-managed auth project to your own account](actions/transfer-neon-auth-provider-project.md) | create | Transfers Neon-managed auth project to your own account in Neon. |
| [Transfer projects from personal account to organization](actions/transfer-projects-from-user-to-org.md) | create | Transfers projects to an organization in Neon. |
| [Update email server configuration](actions/update-neon-auth-email-server.md) | update | Updates email server configuration in Neon. |
| [Update OAuth provider](actions/update-neon-auth-oauth-provider.md) | update | Updates an OAuth provider in Neon. |
| [Update project](actions/update-project.md) | update | Updates a project in Neon. |
| [Update snapshot](actions/update-snapshot.md) | update | Updates a snapshot in Neon. |

### R Ol E

| Action | Operation | Description |
| --- | --- | --- |
| [Create role](actions/create-project-branch-role.md) | create | Creates a role in Neon. |
| [Delete role](actions/delete-project-branch-role.md) | delete | Deletes a role from Neon. |
| [Retrieve role details](actions/get-project-branch-role.md) | read | Retrieves role details from Neon. |
| [Retrieve role password](actions/get-project-branch-role-password.md) | read | Retrieves a role password from Neon. |
| [List roles](actions/list-project-branch-roles.md) | read | Retrieves roles from Neon. |
| [Reset role password](actions/reset-project-branch-role-password.md) | create | Resets a role password in Neon. |

### U Se R

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve current user details](actions/get-current-user-info.md) | read | Retrieves current user details from Neon. |

