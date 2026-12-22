# <img src="https://images.mindcloud.co/apps/icons/cpsc-icon_1777488775398.jpeg" alt="CPSC Recalls Retrieval logo" width="28" height="28"> CPSC Recalls Retrieval: Universal API

Retrieve publicly available recall records from the U.S. Consumer Product Safety Commission recall database via the official CPSC Recall Retrieval REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cPSCRecallsRetrieval/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cpsc.gov/Recalls/CPSC-Recalls-Application-Program-Interface-API-Information?language=en
- **Vendor API docs:** https://www.cpsc.gov/Recalls/CPSC-Recalls-Application-Program-Interface-API-Information?language=en

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Recalls](actions/search-recalls.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cPSCRecallsRetrieval/actions/search-recalls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Recall

| Action | Operation | Description |
| --- | --- | --- |
| [Search Recalls](actions/search-recalls.md) | read | Finds public product recalls in CPSC by search fields. |

