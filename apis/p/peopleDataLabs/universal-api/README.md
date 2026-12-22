# <img src="https://images.mindcloud.co/apps/icons/people-data-labs_1774041909455.png" alt="People Data Labs logo" width="28" height="28"> People Data Labs: Universal API

Enrich person, company, and IP data with People Data Labs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peopleDataLabs/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.peopledatalabs.com/
- **Vendor API docs:** https://docs.peopledatalabs.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Clean Location](actions/clean-location.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/clean-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "san francisco, california, united states"
  }
}'
```

## Actions (11)

### Autocomplete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete](actions/autocomplete.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Enrich Companies](actions/bulk-enrich-companies.md) | read |  |
| [Clean Company](actions/clean-company.md) | read |  |
| [Enrich Company](actions/enrich-company.md) | read |  |
| [Search Companies](actions/search-companies.md) | read |  |

### Ip

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich IP](actions/enrich-ip.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Clean Location](actions/clean-location.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Enrich People](actions/bulk-enrich-people.md) | read |  |
| [Enrich Person](actions/enrich-person.md) | read |  |
| [Search People](actions/search-people.md) | read |  |

### School

| Action | Operation | Description |
| --- | --- | --- |
| [Clean School](actions/clean-school.md) | read |  |

