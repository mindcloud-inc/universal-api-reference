# <img src="https://images.mindcloud.co/apps/icons/pixiebrix-icon_1777920857881.png" alt="PixieBrix logo" width="28" height="28"> PixieBrix: Universal API

Build and manage PixieBrix teams, packages, deployments, databases, records, and related admin resources through the PixieBrix Developer API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pixieBrix/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pixiebrix.com
- **Vendor API docs:** https://docs.pixiebrix.com/developer-api/making-an-api-request

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Health Check](actions/health-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Asset](actions/get-database-asset.md) | read | Retrieves a database asset from PixieBrix. |
| [List Database Assets](actions/list-database-assets.md) | read | Retrieves assets from a PixieBrix database. |

### Database Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database Record](actions/create-database-record.md) | create | Creates a database record in PixieBrix, merging by key if needed. |
| [Get Database Record](actions/get-database-record.md) | read | Retrieves a record from a PixieBrix database. |
| [List Database Records](actions/list-database-records.md) | read | Retrieves records from a PixieBrix database. |
| [Update Database Record](actions/update-database-record.md) | update | Updates a database record in PixieBrix, creating it if needed. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database](actions/get-database.md) | read | Retrieves a database from PixieBrix. |
| [List Databases](actions/list-databases.md) | read | Retrieves databases from a PixieBrix organization. |

### Deployment Error

| Action | Operation | Description |
| --- | --- | --- |
| [List Deployment Errors](actions/list-deployment-errors.md) | read | Retrieves recent deployment errors from PixieBrix. |

### Deployments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a deployment from PixieBrix. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves deployments from a PixieBrix organization. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from PixieBrix. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups in a PixieBrix organization. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Memberships](actions/list-organization-memberships.md) | read | Retrieves memberships for an organization in PixieBrix. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from PixieBrix. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves the current user's organizations from PixieBrix. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package](actions/get-package.md) | read | Retrieves a package from PixieBrix. |
| [List Packages](actions/list-packages.md) | read | Retrieves packages from a PixieBrix organization. |

### Package Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Package Versions](actions/list-package-versions.md) | read | Retrieves versions for a PixieBrix package. |

### Registry Brick

| Action | Operation | Description |
| --- | --- | --- |
| [Get Registry Brick](actions/get-registry-brick.md) | read | Retrieves a brick package from the PixieBrix registry. |
| [List Registry Bricks](actions/list-registry-bricks.md) | read | Retrieves brick packages from the PixieBrix registry. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves the PixieBrix API health status. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from PixieBrix. |
| [Get Organization Member](actions/get-organization-member.md) | read | Retrieves an organization member from PixieBrix. |

