# <img src="https://images.mindcloud.co/apps/icons/n-ycsquirrel-census_1785420737431.png" alt="NYC Squirrel Census logo" width="28" height="28"> NYC Squirrel Census: Universal API

Read historical 2018 Central Park squirrel sightings from the NYC Open Data Socrata dataset.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nYCSquirrelCensus/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://data.cityofnewyork.us/Environment/2018-Central-Park-Squirrel-Census-Squirrel-Data/vfnx-vebw
- **Vendor API docs:** https://dev.socrata.com/foundry/data.cityofnewyork.us/vfnx-vebw

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List squirrel sightings](actions/list-squirrel-sightings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nYCSquirrelCensus/actions/list-squirrel-sightings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (1)

### Squirrel Sighting

| Action | Operation | Description |
| --- | --- | --- |
| [List squirrel sightings](actions/list-squirrel-sightings.md) | read |  |

