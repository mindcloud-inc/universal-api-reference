# <img src="https://images.mindcloud.co/apps/icons/logo-kis-marron-ovm-pcr0z_1775655798465.png" alt="KIS logo" width="28" height="28"> KIS: Universal API

Connect to KIS with an app token and secret, then list data tables and create, read, update, or delete records in KIS data tables.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kIS/latest
- **Category:** IT Operations / Database
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kis.work/
- **Vendor API docs:** https://doc.getkis.io/documentation/documentation-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tables](actions/list-tables.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kIS/actions/list-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Sign In](actions/sign-in.md) | read | Signs in to the KIS API. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Tables](actions/list-tables.md) | read | Retrieves all data table structures from KIS. |
| [Wipe Table](actions/wipe-table.md) | delete | Deletes all records from a KIS data table. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Records](actions/create-records.md) | create | Creates one or more records in a KIS data table. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from a KIS data table. |
| [List Records](actions/list-records.md) | read | Retrieves all records from a KIS data table. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a KIS data table. |

