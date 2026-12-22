# <img src="https://images.mindcloud.co/apps/icons/apple-touch-icon_1775059458916.png" alt="Bytesafe logo" width="28" height="28"> Bytesafe: Universal API

Bytesafe is a secure package registry and dependency firewall platform for managing internal packages, upstream sources, vulnerabilities, licenses, and team access controls.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bytesafe/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bytesafe.dev/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bytesafe/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Advisory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Advisory](actions/get-advisory.md) | read | Retrieves a vulnerability advisory from Bytesafe. |
| [List Latest Advisories](actions/list-latest-advisories.md) | read | Retrieves the latest advisories from Bytesafe. |

### Artifact Credential

| Action | Operation | Description |
| --- | --- | --- |
| [List Artifact Credentials](actions/list-artifact-credentials.md) | read |  |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get GitHub Integration Status](actions/get-git-hub-integration-status.md) | read | Retrieves GitHub integration status from Bytesafe. |
| [Get Slack Integration Status](actions/get-slack-integration-status.md) | read | Retrieves Slack integration status from Bytesafe. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Invites](actions/list-team-invites.md) | read | Retrieves team invites from your Bytesafe workspace. |

### Issue Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Count](actions/get-issue-count.md) | read | Retrieves an issue count from Bytesafe reports. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue](actions/get-issue.md) | read | Retrieves issue details from your Bytesafe workspace. |
| [List Issues](actions/list-issues.md) | read | Retrieves issues from your Bytesafe workspace. |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [Get License](actions/get-license.md) | read | Retrieves package license details from Bytesafe. |
| [List Licenses](actions/list-licenses.md) | read | Retrieves package licenses from your Bytesafe workspace. |

### Licensed Package

| Action | Operation | Description |
| --- | --- | --- |
| [List Licensed Packages](actions/list-licensed-packages.md) | read | Retrieves licensed packages from a Bytesafe registry. |

### Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Limits](actions/get-limits.md) | read |  |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Storage Metrics](actions/get-storage-metrics.md) | read | Retrieves storage metrics from Bytesafe dashboards. |
| [Initialize Metrics](actions/initialize-metrics.md) | read |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from your Bytesafe account. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package](actions/get-package.md) | read | Retrieves package details from a Bytesafe registry. |

### Package Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Package Activity](actions/list-package-activity.md) | read | Retrieves package activity from Bytesafe dashboards. |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Get License Policy](actions/get-license-policy.md) | read | Retrieves a license compliance policy from Bytesafe. |
| [List License Policies](actions/list-license-policies.md) | read | Retrieves license compliance policies from Bytesafe. |

### Quarantined Package

| Action | Operation | Description |
| --- | --- | --- |
| [List Quarantined Packages](actions/list-quarantined-packages.md) | read | Retrieves quarantined packages from a Bytesafe registry. |

### Registry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Registry](actions/get-registry.md) | read | Retrieves a registry from your Bytesafe workspace. |
| [List Registries](actions/list-registries.md) | read | Retrieves registries from your Bytesafe workspace. |

### Registry Graph

| Action | Operation | Description |
| --- | --- | --- |
| [Get Registry Graph](actions/get-registry-graph.md) | read | Retrieves a registry graph from Bytesafe dashboards. |

### Repositories

| Action | Operation | Description |
| --- | --- | --- |
| [List Source Repositories](actions/list-source-repositories.md) | read |  |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List IAM Roles](actions/list-iam-roles.md) | read | Retrieves role-based access control roles from Bytesafe. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [List Sessions](actions/list-sessions.md) | read |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from your Bytesafe workspace. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from your Bytesafe workspace. |

### Vulnerabilities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vulnerability](actions/get-vulnerability.md) | read | Retrieves vulnerability details from the Bytesafe advisory database. |

