# <img src="https://images.mindcloud.co/apps/icons/favicon-help-peliqan-io-48x48_1775761351112.png" alt="Peliqan logo" width="28" height="28"> Peliqan: Universal API

Manage Peliqan data warehouses, apps, groups, users, and queries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peliqan/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://peliqan.io
- **Vendor API docs:** https://help.peliqan.io/peliqan-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peliqan/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [List Applications](actions/list-applications.md) | read | Retrieves applications from Peliqan. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Peliqan. |

