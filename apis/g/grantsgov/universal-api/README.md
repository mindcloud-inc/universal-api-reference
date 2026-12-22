# <img src="https://images.mindcloud.co/apps/icons/33babbf4-122d-4aab-86d2-bc31933de3cc-0_1776706058616.png" alt="Grants.gov logo" width="28" height="28"> Grants.gov: Universal API

Search public federal grant opportunities and retrieve opportunity details through the Grants.gov Applicant REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grantsgov/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.grants.gov
- **Vendor API docs:** https://grants.gov/api/api-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Opportunity](actions/fetch-opportunity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grantsgov/actions/fetch-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "opportunityId": 1
  }
}'
```

## Actions (2)

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Opportunity](actions/fetch-opportunity.md) | read | Retrieves grant opportunity details from Grants.gov by opportunity ID. |
| [Search Opportunities](actions/search-opportunities.md) | read | Finds grant opportunities in Grants.gov by public search filters. |

