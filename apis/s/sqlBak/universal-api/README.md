# <img src="https://images.mindcloud.co/apps/icons/sql-bak_1777305218562.png" alt="SqlBak logo" width="28" height="28"> SqlBak: Universal API

Manage database backups, servers, jobs, and backup health

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sqlBak/latest
- **Category:** IT Operations / Database
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sqlbak.com/
- **Vendor API docs:** https://sqlbak.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sqlBak/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account information from SqlBak. |

### Dbms Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List DBMS Connections](actions/list-dbms-connections.md) | read | Retrieves DBMS connections from SqlBak. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [List Destinations](actions/list-destinations.md) | read | Retrieves destinations from SqlBak. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from SqlBak. |

### Server

| Action | Operation | Description |
| --- | --- | --- |
| [List Servers](actions/list-servers.md) | read | Retrieves servers from SqlBak. |

