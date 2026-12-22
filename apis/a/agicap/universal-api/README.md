# <img src="https://images.mindcloud.co/apps/icons/1200x630wa_1776776237518.jpeg" alt="Agicap logo" width="28" height="28"> Agicap: Universal API

Agicap is a cash flow, treasury, payments, accounts payable, and accounts receivable platform. Its public API supports Treasury Bank Journal exports and organization entity lookup.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agicap/latest
- **Category:** Commerce / Accounting
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://agicap.com
- **Vendor API docs:** https://api.agicap.com/treasury-bank-journal/detailed_documentation.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bank Journal Export Details](actions/get-bank-journal-export-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agicap/actions/get-bank-journal-export-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityId": "140010",
    "exportId": "47a62f3d-6885-4f33-a7d2-40a4470b3a5f"
  }
}'
```

## Actions (4)

### Bank Journal Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bank Journal Export](actions/create-bank-journal-export.md) | create | Creates a bank journal export in Agicap for ready-to-export entries. |
| [Get Bank Journal Export Details](actions/get-bank-journal-export-details.md) | read | Retrieves details for a bank journal export from Agicap. |
| [List Bank Journal Exports](actions/list-bank-journal-exports.md) | read | Retrieves previous bank journal exports from Agicap. |

### Organization Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Entities](actions/list-organization-entities.md) | read | Retrieves organization entities for an Agicap organization. |

