# <img src="https://images.mindcloud.co/apps/icons/airtable_1773336776952.png" alt="Airtable logo" width="28" height="28"> Airtable: Universal API

Build apps, organize data, automate workflows, and collaborate across teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airtable/latest
- **Category:** IT Operations / Database
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://airtable.com/developers/web/api/
- **Vendor API docs:** https://airtable.com/developers/web/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bases](actions/list-bases.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airtable/actions/list-bases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Base

| Action | Operation | Description |
| --- | --- | --- |
| [List Bases](actions/list-bases.md) | read | Retrieves accessible bases from the Airtable account. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in a specific Airtable table. |
| [Get Record](actions/get-record.md) | read | Retrieves a specific record from an Airtable table. |
| [List Records](actions/list-records.md) | read | Retrieves records from a specific Airtable table. |
| [List Records - Compact](actions/list-records-compact.md) | read | Retrieves selected fields from records in a specific Airtable table. |
| [Update Multiple Records](actions/update-multiple-records.md) | update | Updates multiple records in a specific Airtable table, or upserts them when enabled. |
| [Update Record](actions/update-record.md) | update | Updates a record in a specific Airtable table. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a new table in a specific Airtable base. |

