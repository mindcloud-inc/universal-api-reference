# <img src="https://images.mindcloud.co/apps/icons/seal-of-the-united-states-environmental-protection-agency_1776801662926.png" alt="Environmental Protection Agency logo" width="28" height="28"> Environmental Protection Agency: Universal API

Access EPA Air Quality System (AQS) metadata, monitor inventory, ambient air sample measurements, summary data, and quality assurance records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/environmentalProtectionAgency/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.epa.gov
- **Vendor API docs:** https://aqs.epa.gov/aqsweb/documents/data_api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List States](actions/list-states.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-states/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Annual Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Annual Data By Box](actions/get-annual-data-by-box.md) | read | Retrieves annual summary data for a bounding box from EPA AQS. |
| [Get Annual Data By CBSA](actions/get-annual-data-by-cbsa.md) | read | Retrieves annual summary data for a CBSA from EPA AQS. |
| [Get Annual Data By County](actions/get-annual-data-by-county.md) | read | Retrieves annual summary data for a county from EPA AQS. |
| [Get Annual Data By Site](actions/get-annual-data-by-site.md) | read | Retrieves annual summary data for a site from EPA AQS. |
| [Get Annual Data By State](actions/get-annual-data-by-state.md) | read | Retrieves annual summary data for a state from EPA AQS. |

### Api Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Availability](actions/check-api-availability.md) | read | Retrieves API availability status from EPA AQS. |

### Cbsa

| Action | Operation | Description |
| --- | --- | --- |
| [List CBSAs](actions/list-cbsas.md) | read | Retrieves CBSAs from EPA AQS. |

### County

| Action | Operation | Description |
| --- | --- | --- |
| [List Counties By State](actions/list-counties-by-state.md) | read | Retrieves counties for a state from EPA AQS. |

### Daily Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Data By Box](actions/get-daily-data-by-box.md) | read | Retrieves daily summary data for a bounding box from EPA AQS. |
| [Get Daily Data By CBSA](actions/get-daily-data-by-cbsa.md) | read | Retrieves daily summary data for a CBSA from EPA AQS. |
| [Get Daily Data By County](actions/get-daily-data-by-county.md) | read | Retrieves daily summary data for a county from EPA AQS. |
| [Get Daily Data By Site](actions/get-daily-data-by-site.md) | read | Retrieves daily summary data for a site from EPA AQS. |
| [Get Daily Data By State](actions/get-daily-data-by-state.md) | read | Retrieves daily summary data for a state from EPA AQS. |

### Known Issue

| Action | Operation | Description |
| --- | --- | --- |
| [List Known Issues](actions/list-known-issues.md) | read | Retrieves known issues from EPA AQS. |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monitors By Box](actions/get-monitors-by-box.md) | read | Retrieves monitors for a bounding box from EPA AQS. |
| [Get Monitors By CBSA](actions/get-monitors-by-cbsa.md) | read | Retrieves monitors for a CBSA from EPA AQS. |
| [Get Monitors By County](actions/get-monitors-by-county.md) | read | Retrieves monitors for a county from EPA AQS. |
| [Get Monitors By Site](actions/get-monitors-by-site.md) | read | Retrieves monitors for a site from EPA AQS. |
| [Get Monitors By State](actions/get-monitors-by-state.md) | read | Retrieves monitors for a state from EPA AQS. |

### Monitoring Agency

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitoring Agencies](actions/list-monitoring-agencies.md) | read | Retrieves monitoring agencies from EPA AQS. |

### Monitoring Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites By County](actions/list-sites-by-county.md) | read | Retrieves monitoring sites for a county from EPA AQS. |

### Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [List Parameters By Class](actions/list-parameters-by-class.md) | read | Retrieves parameters for a class from EPA AQS. |

### Parameter Class

| Action | Operation | Description |
| --- | --- | --- |
| [List Parameter Classes](actions/list-parameter-classes.md) | read | Retrieves parameter classes from EPA AQS. |

### Primary Quality Assurance Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List PQAOs](actions/list-pqaos.md) | read | Retrieves primary quality assurance organizations from EPA AQS. |

### Qa Annual Performance Evaluation

| Action | Operation | Description |
| --- | --- | --- |
| [Get QA Annual Performance Evaluations By County](actions/get-qa-annual-performance-evaluations-by-county.md) | read | Retrieves QA annual performance evaluations for a county from EPA AQS. |
| [Get QA Annual Performance Evaluations By Site](actions/get-qa-annual-performance-evaluations-by-site.md) | read | Retrieves QA annual performance evaluations for a site from EPA AQS. |
| [Get QA Annual Performance Evaluations By State](actions/get-qa-annual-performance-evaluations-by-state.md) | read | Retrieves QA annual performance evaluations for a state from EPA AQS. |

### Quarterly Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quarterly Data By Box](actions/get-quarterly-data-by-box.md) | read | Retrieves quarterly summary data for a bounding box from EPA AQS. |
| [Get Quarterly Data By CBSA](actions/get-quarterly-data-by-cbsa.md) | read | Retrieves quarterly summary data for a CBSA from EPA AQS. |
| [Get Quarterly Data By County](actions/get-quarterly-data-by-county.md) | read | Retrieves quarterly summary data for a county from EPA AQS. |
| [Get Quarterly Data By Site](actions/get-quarterly-data-by-site.md) | read | Retrieves quarterly summary data for a site from EPA AQS. |
| [Get Quarterly Data By State](actions/get-quarterly-data-by-state.md) | read | Retrieves quarterly summary data for a state from EPA AQS. |

### Revision History

| Action | Operation | Description |
| --- | --- | --- |
| [List Revision History](actions/list-revision-history.md) | read | Retrieves revision history from EPA AQS. |

### Sample Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sample Data By Box](actions/get-sample-data-by-box.md) | read | Retrieves sample data for a bounding box from EPA AQS. |
| [Get Sample Data By CBSA](actions/get-sample-data-by-cbsa.md) | read | Retrieves sample data for a CBSA from EPA AQS. |
| [Get Sample Data By County](actions/get-sample-data-by-county.md) | read | Retrieves sample data for a county from EPA AQS. |
| [Get Sample Data By Site](actions/get-sample-data-by-site.md) | read | Retrieves sample data for a site from EPA AQS. |
| [Get Sample Data By State](actions/get-sample-data-by-state.md) | read | Retrieves sample data for a state from EPA AQS. |

### Service Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields By Service](actions/list-fields-by-service.md) | read | Retrieves field definitions for a selected EPA AQS service. |

### State

| Action | Operation | Description |
| --- | --- | --- |
| [List States](actions/list-states.md) | read | Retrieves states from EPA AQS. |

