# GSA Per Diem: Universal API

Retrieve official GSA continental U.S. per diem lodging and meals and incidental expense rates by city, state, ZIP code, or fiscal year.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gSAPerDiem/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gsa.gov/travel/plan-a-trip/per-diem-rates
- **Vendor API docs:** https://open.gsa.gov/api/perdiem/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List CONUS M&IE Breakdown Rates](actions/list-conus-mie-breakdown-rates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-mie-breakdown-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": "2026"
  }
}'
```

## Actions (6)

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Per Diem Rates by City](actions/get-per-diem-rates-by-city.md) | read | Retrieves per diem rates from GSA Per Diem by city. |
| [Get Per Diem Rates by ZIP Code](actions/get-per-diem-rates-by-zip-code.md) | read | Retrieves per diem rates from GSA Per Diem by ZIP code. |
| [List CONUS Lodging Rates](actions/list-conus-lodging-rates.md) | read | Retrieves CONUS lodging rates from GSA Per Diem. |
| [List CONUS M&IE Breakdown Rates](actions/list-conus-mie-breakdown-rates.md) | read | Retrieves CONUS M&IE breakdown rates from GSA Per Diem. |
| [List CONUS ZIP Code Destination IDs](actions/list-conus-zip-code-destination-ids.md) | read | Retrieves CONUS ZIP code destination IDs from GSA Per Diem. |
| [List Per Diem Rates by State](actions/list-per-diem-rates-by-state.md) | read | Retrieves per diem rates from GSA Per Diem by state. |

