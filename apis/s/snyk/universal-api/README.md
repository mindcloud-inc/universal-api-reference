# <img src="https://images.mindcloud.co/apps/icons/snyk_1776264927054.png" alt="Snyk logo" width="28" height="28"> Snyk: Universal API

Snyk is a developer security platform for managing organizations, projects, issues, targets, integrations, and reporting through the Snyk REST and v1 APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snyk/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 60
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://snyk.io
- **Vendor API docs:** https://docs.snyk.io/snyk-api/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Access Requests](actions/get-access-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snyk/actions/get-access-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (60)

### Access Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Access Requests](actions/get-access-requests.md) | read | Retrieves access requests for the current Snyk user. |

### Api Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read | Retrieves an API version specification from Snyk. |
| [List API Versions](actions/list-api-versions.md) | read | Retrieves available API versions from Snyk. |

### App Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List App Bots](actions/get-app-bots.md) | read | Retrieves app bots from a Snyk organization. |

### App Install

| Action | Operation | Description |
| --- | --- | --- |
| [List Group App Installs](actions/get-app-installs-for-group.md) | read | Retrieves app installs from a Snyk group. |
| [List Organization App Installs](actions/get-app-installs-for-org.md) | read | Retrieves app installs from a Snyk organization. |
| [List User App Installs](actions/get-app-installs-for-user.md) | read | Retrieves app installs for the current Snyk user. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get App By Client ID](actions/get-app.md) | read | Retrieves an app from a Snyk organization by client ID. |
| [Get App By ID](actions/get-app-by-id.md) | read | Retrieves a created app from a Snyk organization. |
| [List Organization Apps](actions/get-apps.md) | read | Retrieves apps from a Snyk organization. |
| [List Organization App Creations](actions/get-org-apps.md) | read | Retrieves created apps from a Snyk organization. |
| [List User Installed Apps](actions/get-user-installed-apps.md) | read | Retrieves installed apps for the current Snyk user. |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from a Snyk group. |
| [List Group Inventory Assets](actions/list-assets-group.md) | read | Retrieves inventory assets from a Snyk group. |
| [List Related Assets](actions/list-related-assets.md) | read | Retrieves related assets from a Snyk asset. |

### Asset Filter Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Asset Filter Fields](actions/get-filter-fields-group.md) | read | Retrieves asset filter fields from a Snyk group. |

### Asset Filter Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Asset Filter Values](actions/get-filter-values-group.md) | read | Retrieves asset filter values from a Snyk group. |

### Asset Group Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Asset Group Fields](actions/get-group-fields-group.md) | read | Retrieves asset group fields from a Snyk group. |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Audit Logs](actions/list-group-audit-logs.md) | read | Searches audit logs in a Snyk group. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from a Snyk organization. |
| [List Collections](actions/get-collections.md) | read | Retrieves collections from a Snyk organization. |

### Custom Base Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Base Image](actions/get-custom-base-image.md) | read | Retrieves a custom base image from Snyk. |
| [List Custom Base Images](actions/get-custom-base-images.md) | read | Retrieves custom base images from Snyk. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Policy Events](actions/get-org-policy-events.md) | read | Retrieves policy events from a Snyk organization. |

### Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Export](actions/get-group-export.md) | read | Retrieves an export from a Snyk group. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from the Snyk API. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups available to the current Snyk user. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Issue](actions/get-group-issue-by-issue-id.md) | read | Retrieves an issue from a Snyk group. |
| [List Package Issues](actions/get-issues-per-purl.md) | read | Retrieves package issues from Snyk by package URL. |
| [Get Organization Issue](actions/get-org-issue-by-issue-id.md) | read | Retrieves an issue from a Snyk organization. |
| [List Group Issues](actions/list-group-issues.md) | read | Retrieves issues from a Snyk group. |
| [List Organization Issues](actions/list-org-issues.md) | read | Retrieves issues from a Snyk organization. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [List Tenant Memberships](actions/get-tenant-memberships.md) | read | Retrieves tenant memberships from the Snyk API. |
| [List Group Memberships](actions/list-group-memberships.md) | read | Retrieves group memberships from the Snyk API. |
| [List Group Organization Memberships](actions/list-group-user-org-memberships.md) | read | Retrieves group organization memberships for a Snyk user. |
| [List Organization Memberships](actions/list-org-memberships.md) | read | Retrieves organization memberships from the Snyk API. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-org.md) | read | Retrieves an organization from the Snyk API. |
| [List Organizations](actions/list-orgs.md) | read | Retrieves organizations available to the current Snyk user. |
| [List Organizations In Group](actions/list-orgs-in-group.md) | read | Retrieves organizations from a Snyk group. |

### Personal Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [List Personal Access Tokens](actions/list-personal-access-token.md) | read | Retrieves personal access tokens for the current Snyk user. |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Policies](actions/get-org-policies.md) | read | Retrieves policies from a Snyk organization. |
| [Get Organization Policy](actions/get-org-policy.md) | read | Retrieves a policy from a Snyk organization. |
| [List Group Policies](actions/list-group-policies.md) | read | Retrieves policies from a Snyk group. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Project](actions/get-org-project.md) | read | Retrieves an organization project from Snyk. |
| [List Collection Projects](actions/get-projects-of-collection.md) | read | Retrieves projects from a Snyk collection. |
| [List Asset Projects](actions/list-asset-projects.md) | read | Retrieves projects from a Snyk asset. |
| [List Organization Projects](actions/list-org-projects.md) | read | Retrieves organization projects from the Snyk API. |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Service Accounts](actions/get-many-group-service-account.md) | read | Retrieves service accounts from a Snyk group. |
| [List Organization Service Accounts](actions/get-many-org-service-accounts.md) | read | Retrieves service accounts from a Snyk organization. |
| [Get Group Service Account](actions/get-one-group-service-account.md) | read | Retrieves a service account from a Snyk group. |
| [Get Organization Service Account](actions/get-one-org-service-account.md) | read | Retrieves a service account from a Snyk organization. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [List User App Sessions](actions/get-user-app-sessions.md) | read | Retrieves app sessions for the current Snyk user. |

### Sso Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Group SSO Connections](actions/list-group-sso-connections.md) | read | Retrieves SSO connections from a Snyk group. |

### Sso User

| Action | Operation | Description |
| --- | --- | --- |
| [List Group SSO Connection Users](actions/list-group-sso-connection-users.md) | read | Retrieves users from a Snyk group SSO connection. |

### Target

| Action | Operation | Description |
| --- | --- | --- |
| [Get Target](actions/get-orgs-target.md) | read | Retrieves a target from a Snyk organization. |
| [List Targets](actions/get-orgs-targets.md) | read | Retrieves targets from a Snyk organization. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant](actions/get-tenant.md) | read | Retrieves a tenant from the Snyk API. |
| [List Tenants](actions/list-tenants.md) | read | Retrieves tenants available to the current Snyk user. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Self](actions/get-self.md) | read | Retrieves details for the current Snyk user. |
| [Get User](actions/get-user.md) | read | Retrieves a user from a Snyk organization. |

