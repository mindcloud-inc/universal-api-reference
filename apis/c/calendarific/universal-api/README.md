# <img src="https://images.mindcloud.co/apps/icons/calendarific_1777493216911.png" alt="Calendarific logo" width="28" height="28"> Calendarific: Universal API

Calendarific provides worldwide holiday and observance data across countries, states, regions, and languages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calendarific/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://calendarific.com/
- **Vendor API docs:** https://calendarific.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendarific/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported countries from Calendarific. |

### Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [List Holidays](actions/list-holidays.md) | read | Retrieves holidays from Calendarific by country and year. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves supported languages from Calendarific. |

