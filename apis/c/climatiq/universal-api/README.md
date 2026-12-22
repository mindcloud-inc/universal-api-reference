# <img src="https://images.mindcloud.co/apps/icons/climatiq-icon_1777493014949.jpeg" alt="Climatiq logo" width="28" height="28"> Climatiq: Universal API

Climatiq calculates carbon emissions and CO2e estimates from activity data, energy use, freight, procurement spend, industry classifications, and emission-factor reference data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/climatiq/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.climatiq.io
- **Vendor API docs:** https://www.climatiq.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Data Versions](actions/get-data-versions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/climatiq/actions/get-data-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Data Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Versions](actions/get-data-versions.md) | read | Retrieves available data versions from Climatiq. |

### Emission Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Emissions](actions/estimate-emissions.md) | create | Estimates emissions in Climatiq from activity data. |

### Emission Factor

| Action | Operation | Description |
| --- | --- | --- |
| [Search Emission Factors](actions/search-emission-factors.md) | read | Finds emission factors in Climatiq by search criteria. |

### Unit Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unit Types](actions/get-unit-types.md) | read | Retrieves available unit types from Climatiq. |

