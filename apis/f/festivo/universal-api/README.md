# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-getfestivo-com-48x48_1777483116556.png" alt="Festivo logo" width="28" height="28"> Festivo: Universal API

Festivo provides a public holidays API for retrieving country holiday calendars, supported countries, regional observances, substitute holidays, and localized holiday metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/festivo/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getfestivo.com
- **Vendor API docs:** https://docs.getfestivo.com/docs/products/public-holidays-api/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available Countries](actions/list-available-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/festivo/actions/list-available-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Countries](actions/list-available-countries.md) | read | Retrieves available country codes from Festivo. |

### Public Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Holidays](actions/list-public-holidays.md) | read | Retrieves public holidays for a country and year from Festivo. |

