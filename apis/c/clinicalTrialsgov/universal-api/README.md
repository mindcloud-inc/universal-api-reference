# <img src="https://images.mindcloud.co/apps/icons/clinical-trialsgov_1776366299122.png" alt="ClinicalTrials.gov logo" width="28" height="28"> ClinicalTrials.gov: Universal API

ClinicalTrials.gov is the U.S. National Library of Medicine's public registry and results database for clinical studies. This app wraps the modernized ClinicalTrials.gov REST API v2 for study search, record retrieval, metadata, search areas, enums, and statistics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clinicalTrialsgov/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clinicaltrials.gov/
- **Vendor API docs:** https://clinicaltrials.gov/data-api/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Version](actions/get-api-version.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-api-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Database Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Size Statistics](actions/get-database-size-statistics.md) | read |  |

### Enum

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enums](actions/get-enums.md) | read |  |

### Field Size Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field Size Statistics](actions/get-field-size-statistics.md) | read |  |

### Field Value Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field Value Statistics](actions/get-field-value-statistics.md) | read |  |

### Metadata Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Studies Metadata](actions/get-studies-metadata.md) | read |  |

### Search Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Areas](actions/get-search-areas.md) | read |  |

### Study

| Action | Operation | Description |
| --- | --- | --- |
| [Get Study](actions/get-study.md) | read |  |
| [Search Studies](actions/search-studies.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Study CSV](actions/get-study-csv.md) | read |  |
| [Get Study FHIR JSON](actions/get-study-fhir-json.md) | read |  |
| [Get Study JSON ZIP](actions/get-study-json-zip.md) | read |  |
| [Get Study RIS](actions/get-study-ris.md) | read |  |
| [Search Studies CSV](actions/search-studies-csv.md) | read |  |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read |  |

