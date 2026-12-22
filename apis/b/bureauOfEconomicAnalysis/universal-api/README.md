# <img src="https://images.mindcloud.co/apps/icons/bea-final-logo-blue-backing_1778000497400.png" alt="Bureau of Economic Analysis logo" width="28" height="28"> Bureau of Economic Analysis: Universal API

Access BEA published economic statistics and metadata, including national, regional, international, and industry account datasets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bureauOfEconomicAnalysis/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bea.gov
- **Vendor API docs:** https://apps.bea.gov/api/_pdf/bea_web_service_api_user_guide.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Dataset List](actions/get-dataset-list.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-dataset-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Api Dataset Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Dataset Metadata](actions/get-api-dataset-metadata.md) | read | Retrieves API dataset metadata from the Bureau of Economic Analysis. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset List](actions/get-dataset-list.md) | read | Retrieves available datasets from the Bureau of Economic Analysis. |

### Filtered Parameter Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Filtered Parameter Values](actions/get-filtered-parameter-values.md) | read | Retrieves filtered parameter values for a Bureau of Economic Analysis dataset. |

### Fixed Assets Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fixed Assets Data](actions/get-fixed-assets-data.md) | read | Retrieves fixed assets data from the Bureau of Economic Analysis. |

### Gdp By Industry Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get GDP by Industry Data](actions/get-gdp-by-industry-data.md) | read | Retrieves GDP by industry data from the Bureau of Economic Analysis. |

### Iip Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get IIP Data](actions/get-iip-data.md) | read | Retrieves IIP data from the Bureau of Economic Analysis. |

### Input-output Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Input-Output Data](actions/get-input-output-data.md) | read | Retrieves input-output data from the Bureau of Economic Analysis. |

### International Services Sta Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get International Services STA Data](actions/get-international-services-sta-data.md) | read | Retrieves international services STA data from the Bureau of Economic Analysis. |

### International Services Trade Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get International Services Trade Data](actions/get-international-services-trade-data.md) | read | Retrieves international services trade data from the Bureau of Economic Analysis. |

### Ita Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get ITA Data](actions/get-ita-data.md) | read | Retrieves ITA data from the Bureau of Economic Analysis. |

### Mne Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get MNE Data](actions/get-mne-data.md) | read | Retrieves MNE data from the Bureau of Economic Analysis. |

### Nipa Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get NIPA Data](actions/get-nipa-data.md) | read | Retrieves NIPA data from the Bureau of Economic Analysis. |

### Nipa Underlying Detail Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get NIPA Underlying Detail Data](actions/get-nipa-underlying-detail-data.md) | read | Retrieves NIPA underlying detail data from the Bureau of Economic Analysis. |

### Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parameter List](actions/get-parameter-list.md) | read | Retrieves parameters for a Bureau of Economic Analysis dataset. |

### Parameter Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parameter Values](actions/get-parameter-values.md) | read | Retrieves parameter values for a Bureau of Economic Analysis dataset. |

### Regional Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Regional Data](actions/get-regional-data.md) | read | Retrieves regional data from the Bureau of Economic Analysis. |

### Underlying Gdp By Industry Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Underlying GDP by Industry Data](actions/get-underlying-gdp-by-industry-data.md) | read | Retrieves underlying GDP by industry data from the Bureau of Economic Analysis. |

