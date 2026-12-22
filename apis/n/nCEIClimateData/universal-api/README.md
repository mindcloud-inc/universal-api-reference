# <img src="https://images.mindcloud.co/apps/icons/n-ceiclimate-data_1777544962862.png" alt="NCEI Climate Data logo" width="28" height="28"> NCEI Climate Data: Universal API

Access NOAA NCEI Climate Data Online datasets, locations, stations, data types, and observed climate data through the CDO Web Services API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nCEIClimateData/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ncei.noaa.gov/cdo-web/
- **Vendor API docs:** https://www.ncei.noaa.gov/cdo-web/webservices/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Datasets](actions/list-datasets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nCEIClimateData/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (13)

### Climate Data

| Action | Operation | Description |
| --- | --- | --- |
| [List Climate Data](actions/list-climate-data.md) | read | Finds climate data in NCEI Climate Data by dataset and date range. |

### Data Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Category](actions/get-data-category.md) | read | Retrieves data category details from NCEI Climate Data. |
| [List Data Categories](actions/list-data-categories.md) | read | Finds data categories in NCEI Climate Data by filter criteria. |

### Data Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Type](actions/get-data-type.md) | read | Retrieves data type details from NCEI Climate Data. |
| [List Data Types](actions/list-data-types.md) | read | Finds data types in NCEI Climate Data by filter criteria. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves dataset details from NCEI Climate Data. |
| [List Datasets](actions/list-datasets.md) | read | Finds climate datasets in NCEI Climate Data by filter criteria. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves location details from NCEI Climate Data. |
| [List Locations](actions/list-locations.md) | read | Finds locations in NCEI Climate Data by filter criteria. |

### Location Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location Category](actions/get-location-category.md) | read | Retrieves location category details from NCEI Climate Data. |
| [List Location Categories](actions/list-location-categories.md) | read | Finds location categories in NCEI Climate Data by filter criteria. |

### Station

| Action | Operation | Description |
| --- | --- | --- |
| [Get Station](actions/get-station.md) | read | Retrieves station details from NCEI Climate Data. |
| [List Stations](actions/list-stations.md) | read | Finds weather stations in NCEI Climate Data by filter criteria. |

