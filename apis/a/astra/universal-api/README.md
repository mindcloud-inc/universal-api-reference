# <img src="https://images.mindcloud.co/apps/icons/ibm-logo_1780949399106.png" alt="Astra logo" width="28" height="28"> Astra: Universal API

Manage Astra organizations, databases, roles, and tokens

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/astra/latest
- **Category:** IT Operations / Database
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ibm.com/products/datastax
- **Vendor API docs:** https://docs.datastax.com/en/astra-api-docs/_attachments/devops-api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Org](actions/get-current-org.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-current-org/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in Astra. |
| [Get Database](actions/get-database.md) | read | Retrieves one Astra database by ID. |
| [List Databases](actions/list-databases.md) | read | Retrieves database records from Astra. |

### Database Datacenter

| Action | Operation | Description |
| --- | --- | --- |
| [List Database Datacenters](actions/list-database-datacenters.md) | read | Retrieves datacenters for an Astra database. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Org](actions/get-current-org.md) | read | Retrieves the current organization from Astra. |

### Organization User

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Users](actions/list-organization-users.md) | read | Retrieves organization users from Astra. |

### Private Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Datacenter Private Link](actions/get-datacenter-private-link.md) | read | Retrieves private link details for an Astra datacenter. |
| [List Organization Private Links](actions/list-organization-private-links.md) | read | Retrieves private link connections for an Astra organization. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Regions](actions/list-available-regions.md) | read | Retrieves available Astra serverless regions. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization User](actions/get-organization-user.md) | read | Retrieves one organization user from Astra. |

