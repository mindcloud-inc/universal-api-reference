# <img src="https://images.mindcloud.co/apps/icons/favicon-www-rijksoverheid-nl-48x48_1777488509522.png" alt="Rijksoverheid logo" width="28" height="28"> Rijksoverheid: Universal API

Official public open data from Rijksoverheid.nl, the central Dutch government information site. Current supported API actions expose Dutch school holiday data from the public REST open-data endpoint.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rijksoverheid/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rijksoverheid.nl
- **Vendor API docs:** https://www.rijksoverheid.nl/opendata

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get School Holidays By School Year](actions/get-school-holidays-by-school-year.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksoverheid/actions/get-school-holidays-by-school-year/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "schoolYear": "2029-2030"
  }
}'
```

## Actions (2)

### School Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [Get School Holidays By School Year](actions/get-school-holidays-by-school-year.md) | read | Retrieves school holidays for a school year from Rijksoverheid. |
| [List School Holidays](actions/list-school-holidays.md) | read | Lists all school holidays from Rijksoverheid. |

