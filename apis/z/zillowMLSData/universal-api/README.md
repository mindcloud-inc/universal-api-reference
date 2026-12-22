# <img src="https://images.mindcloud.co/apps/icons/zillow-mlsdata_1776963742301.png" alt="Zillow MLS Data logo" width="28" height="28"> Zillow MLS Data: Universal API

Bridge-hosted Zillow MLS and OData data access. Requires a Bridge account and approved datasets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zillowMLSData/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zillowgroup.com/developers/api/mls-broker-data/mls-listings/
- **Vendor API docs:** https://bridgedataoutput.com/docs/platform

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List datasets](actions/list-datasets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get data systems](actions/get-data-systems.md) | read | Retrieves data systems from Zillow MLS Data. |
| [List datasets](actions/list-datasets.md) | read | Retrieves available datasets from Zillow MLS Data. |

### Offices

| Action | Operation | Description |
| --- | --- | --- |
| [Get office](actions/get-office.md) | read | Retrieves a specific office from Zillow MLS Data. |
| [Get office (OData)](actions/get-office-o-data.md) | read | Retrieves an office record from Zillow MLS Data using OData. |
| [List offices](actions/list-offices.md) | read | Retrieves offices from a Zillow MLS Data dataset. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get listing](actions/get-listing.md) | read | Retrieves a specific listing from Zillow MLS Data. |
| [Get property (OData)](actions/get-property-o-data.md) | read | Retrieves a property record from Zillow MLS Data using OData. |
| [List IDX field rules (OData)](actions/list-idx-field-rules-o-data.md) | read | Retrieves IDX field rules from Zillow MLS Data using OData. |
| [List IDX properties (OData)](actions/list-idx-properties-o-data.md) | read | Retrieves IDX property records from Zillow MLS Data using OData. |
| [List listings](actions/list-listings.md) | read | Retrieves listings from a Zillow MLS Data dataset. |
| [List properties (OData)](actions/list-properties-o-data.md) | read | Retrieves property records from Zillow MLS Data using OData. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get agent](actions/get-agent.md) | read | Retrieves a specific agent from Zillow MLS Data. |
| [Get member (OData)](actions/get-member-o-data.md) | read | Retrieves a member record from Zillow MLS Data using OData. |
| [List agents](actions/list-agents.md) | read | Retrieves agents from a Zillow MLS Data dataset. |

