# <img src="https://images.mindcloud.co/apps/icons/prisma-hd_1776291094437.png" alt="Prisma Postgres logo" width="28" height="28"> Prisma Postgres: Universal API

Manage Prisma Postgres workspaces, projects, databases, connections, integrations, backups, and usage through the Prisma Management API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/prismaPostgres/latest
- **Category:** IT Operations / Database
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.prisma.io/postgres
- **Vendor API docs:** https://www.prisma.io/docs/management-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection](actions/create-connection.md) | create | Creates a new connection in Prisma Postgres. |
| [Create Database Connection String](actions/create-database-connection-string.md) | create | Creates a database connection string in Prisma Postgres. |
| [Get Connection](actions/get-connection.md) | read | Retrieves a connection from Prisma Postgres. |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from Prisma Postgres. |
| [List Database Connections](actions/list-database-connections.md) | read | Retrieves database connections from Prisma Postgres. |
| [Rotate Connection Credentials](actions/rotate-connection-credentials.md) | update | Rotates credentials for a Prisma Postgres connection. |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in Prisma Postgres. |
| [Create Project Database](actions/create-project-database.md) | create | Creates a new project database in Prisma Postgres. |
| [Get Database](actions/get-database.md) | read | Retrieves a database from Prisma Postgres. |
| [List Databases](actions/list-databases.md) | read | Retrieves databases from Prisma Postgres. |
| [List Project Databases](actions/list-project-databases.md) | read | Retrieves project databases from Prisma Postgres. |
| [Update Database](actions/update-database.md) | update | Updates an existing database in Prisma Postgres. |

### Database Backup

| Action | Operation | Description |
| --- | --- | --- |
| [List Database Backups](actions/list-database-backups.md) | read | Retrieves database backups from Prisma Postgres. |

### Database Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Usage Metrics](actions/get-database-usage-metrics.md) | read | Retrieves database usage metrics from Prisma Postgres. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from Prisma Postgres. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from Prisma Postgres. |
| [List Workspace Integrations](actions/list-workspace-integrations.md) | read | Retrieves workspace integrations from Prisma Postgres. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Prisma Postgres. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Prisma Postgres. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Prisma Postgres. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Prisma Postgres. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [List Prisma Postgres Regions](actions/list-prisma-postgres-regions.md) | read | Retrieves Prisma Postgres regions. |
| [List Regions](actions/list-regions.md) | read | Retrieves regions from Prisma Postgres. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Prisma Postgres. |

