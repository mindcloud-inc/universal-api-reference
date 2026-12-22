# <img src="https://images.mindcloud.co/apps/icons/zillow-agent-reviews_1776963187603.png" alt="Zillow Agent Reviews logo" width="28" height="28"> Zillow Agent Reviews: Universal API

Bridge-hosted Zillow Agent Reviews data access. Requires a Bridge account and access to the reviews dataset.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zillowAgentReviews/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zillowgroup.com/developers/api/agents/agent-reviews/
- **Vendor API docs:** https://bridgedataoutput.com/docs/platform

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List reviewees](actions/list-reviewees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowAgentReviews/actions/list-reviewees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List reviews](actions/list-reviews.md) | read | Retrieves agent reviews from Zillow Agent Reviews. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List reviewees](actions/list-reviewees.md) | read | Retrieves reviewees from Zillow Agent Reviews. |

