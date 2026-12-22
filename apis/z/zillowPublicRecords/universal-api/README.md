# <img src="https://images.mindcloud.co/apps/icons/zillow-public-records_1776963970949.png" alt="Zillow Public Records logo" width="28" height="28"> Zillow Public Records: Universal API

Bridge-hosted Zillow Public Records access. Requires a Bridge account plus approved public-records datasets/databases.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zillowPublicRecords/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zillowgroup.com/developers/api/public-data/public-records-api/
- **Vendor API docs:** https://bridgedataoutput.com/docs/platform

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List assessments](actions/list-assessments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowPublicRecords/actions/list-assessments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List parcel transactions](actions/list-parcel-transactions.md) | read | Retrieves parcel transactions from Zillow Public Records by parcel ID. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List assessments](actions/list-assessments.md) | read | Retrieves public property assessments from Zillow Public Records. |

