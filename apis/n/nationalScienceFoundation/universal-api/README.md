# <img src="https://images.mindcloud.co/apps/icons/national-science-foundation_1776439958284.png" alt="National Science Foundation logo" width="28" height="28"> National Science Foundation: Universal API

Search and retrieve public NSF award records, funding metadata, and project outcomes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nationalScienceFoundation/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nsf.gov
- **Vendor API docs:** https://resources.research.gov/common/webapi/awardapisearch-v1.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Awards](actions/search-awards.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalScienceFoundation/actions/search-awards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (3)

### Award

| Action | Operation | Description |
| --- | --- | --- |
| [Get Award](actions/get-award.md) | read | Retrieves award information from National Science Foundation by ID. |
| [Search Awards](actions/search-awards.md) | read | Finds awards in National Science Foundation by search criteria. |

### Project Outcome Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Award Project Outcomes](actions/get-award-project-outcomes.md) | read | Retrieves a project outcomes report from National Science Foundation. |

