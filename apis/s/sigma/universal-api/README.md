# <img src="https://images.mindcloud.co/apps/icons/sigma_1776371210304.png" alt="Sigma logo" width="28" height="28"> Sigma: Universal API

Sigma is a cloud analytics platform for workbooks, datasets, connections, teams, users, and audit operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sigma/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sigmacomputing.com
- **Vendor API docs:** https://help.sigmacomputing.com/docs/learn-sigma

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Connections](actions/list-connections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Types](actions/list-account-types.md) | read |  |

### Account Type Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Type Permissions](actions/list-account-type-permissions.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection](actions/get-connection.md) | read |  |

### Connection Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Connection Grants](actions/list-connection-grants.md) | read |  |

### Connection Path Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Connection Path Grants](actions/list-connection-path-grants.md) | read |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection Path](actions/get-connection-path.md) | read |  |
| [List Connection Paths](actions/list-connection-paths.md) | read |  |
| [List Connection Table Columns](actions/list-connection-table-columns.md) | read |  |
| [List Connections](actions/list-connections.md) | read |  |
| [Test Connection](actions/test-connection.md) | read |  |

### Data Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Models](actions/list-data-models.md) | read |  |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasets](actions/list-datasets.md) | read |  |

### Deployable Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [List Deployable Tenants](actions/list-deployable-tenants.md) | read |  |

### Deployment Policy

| Action | Operation | Description |
| --- | --- | --- |
| [List Deployment Policies](actions/list-deployment-policies.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read |  |

### Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Grants](actions/list-grants.md) | read |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read |  |
| [List Members (Paginated)](actions/list-members-paginated.md) | read |  |

### Organization Translation File

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Translation Files](actions/list-organization-translation-files.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read |  |

### Saml Service Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List SAML Service Providers](actions/list-saml-service-providers.md) | read |  |

### Shared Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Templates](actions/list-shared-templates.md) | read |  |

### Source Swap Policy

| Action | Operation | Description |
| --- | --- | --- |
| [List Source Swap Policies](actions/list-source-swap-policies.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |
| [List Teams (Paginated)](actions/list-teams-paginated.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [List Tenants](actions/list-tenants.md) | read |  |

### User Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List User Attributes](actions/list-user-attributes.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces (Paginated)](actions/list-workspaces-paginated.md) | read |  |

